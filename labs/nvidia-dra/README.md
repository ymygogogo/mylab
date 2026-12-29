# Kubernetes DRA 场景与实战

## 背景：为什么需要 DRA

一个视频分析服务拆成两个 Pod。一个用 GPU 解码和预处理视频，另一个用 GPU 做模型推理。团队做过容量评估，一张 B200 就能承担两项工作。两个服务需要独立发布，更新预处理服务时，推理服务还要继续运行。

**怎样让两个 Pod 合起来只申请一张 B200，并且在其中一个 Pod 重建后继续用原来的卡？**

### 两个 Pod 各写一张 GPU，会分到几张？

使用 NVIDIA [Device Plugin](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/) 的整卡独占配置时，通常在容器里这样申请 GPU。

```yaml
resources:
  limits:
    nvidia.com/gpu: 1
```

两个 Pod 各写一次，调度器就要为它们找到两张空闲 GPU。假设集群只剩一张空闲卡，先调度的 Pod 可以运行，另一个会因 GPU 不足而等待。即使用 `nodeSelector` 把它们放在同一台服务器上，也只能限定节点。

[NVIDIA Device Plugin 也支持时间切片](https://github.com/NVIDIA/k8s-device-plugin#shared-access-to-gpus)。启用后，多个任务可以共享 GPU，但两个独立的数量请求仍然无法指定**这两个 Pod 必须共用同一张物理卡**。

### DRA 如何让两个 Pod 共用一次分配？

Kubernetes [动态资源分配（DRA）](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/) 把设备申请保存为独立的 `ResourceClaim` 对象。这样，申请几张卡和哪些 Pod 使用这些卡就可以分开声明。

1. **申请一张卡。** 创建名为 `shared-b200` 的 Claim，通过 DeviceClass 筛选 B200，数量设为 1。
2. **两个 Pod 引用同一份申请。** 两者都写 `resourceClaimName: shared-b200`。调度器为这份 Claim 选定一张卡后，两个 Pod 都会调度到这张卡所在的节点。Claim 中可以查到一条设备分配记录和两个使用者。
3. **独立更新服务。** 删除预处理 Pod 后，推理 Pod 继续用卡。新建的预处理 Pod 引用原 Claim，就能重新访问同一张卡。即使两个 Pod 都删除，独立 Claim 仍保留分配，直到显式释放。

共享 Claim 不会自动划分显存和算力。两个服务仍可能相互争用资源，实际部署前需要验证并发负载下的显存占用和推理延迟。

同样的机制也适用于**单卡诊断**。如果某张卡反复出现训练降速，驱动仍报告健康，可以在它空闲时按驱动发布的 UUID 申请该卡，让新旧镜像依次复用这份 Claim。手工设置 [`NVIDIA_VISIBLE_DEVICES`](https://github.com/NVIDIA/k8s-device-plugin#configuration-option-details) 无法让调度器预留指定设备。若要把卡专门留给诊断人员，还需限制谁能创建引用该 Claim 的 Pod。

下面用四个实验，从选择设备型号、共享设备，逐步扩展到 GPU 与网卡的拓扑配对和整机分配。

1. [按型号申请一张 B200](#实战一申请一张-b200)
2. [两个 Pod 共享一张 B200](#实战二两个-pod-共享一张-b200)
3. [为 GPU 配对计算网卡](#实战三让-gpu-和网卡共享-pcie-根)
4. [申请整机计算资源](#实战四申请整机计算资源)

## 实验环境拓扑

[Mokka](https://nvidia.github.io/k8s-test-infra/) 是 NVIDIA 提供的硬件模拟工具。本实验用它模拟 GPU、网卡及其 PCIe 拓扑，让你在没有物理 GPU 的电脑上也能验证 Kubernetes 如何发现、调度和分配设备。

![一个控制节点和两个 worker，每台 worker 发布 8 张 B200 和 12 个网络端口（8 个 CX7 和 4 个 BF3）](docs/assets/dra-environment.svg)

图上半部分展示集群中的设备发现与分配，下半部分展开一台 worker 的模拟硬件。两台 worker 布局相同，各自拥有独立的设备池。

- **从节点往上看**，NVIDIA DRA 发布 GPU，dranet 发布 8 个 CX7 计算端口和两张 BlueField-3 的 4 个端口。
- **从控制面往下看**，调度器选好设备后，目标节点的 kubelet 读取分配结果，调用两个驱动准备设备，再由 containerd 启动容器。图中 CPU 编号表示模拟亲和性，实验没有给容器绑核。

## 准备实验环境

本实验使用 Docker、kind v0.31.0、kubectl v1.35.7、Helm v3.17.3 和 jq。从仓库根目录执行以下命令，按[集群配置](kind-dra.yaml)创建 Kubernetes v1.35.0 集群。

```bash
cd labs/nvidia-dra
kind get clusters
# 确认没有同名集群后再创建
kind create cluster --name mokka-dra --config kind-dra.yaml --wait 180s
```

```text
 • Ready after 12s 💚
Set kubectl context to "kind-mokka-dra"
```

确认当前上下文为 `kind-mokka-dra`，三个节点均为 `Ready`。后续实验使用 `default` 命名空间。

```bash
kubectl config current-context
kubectl get nodes
```

```text
NAME                      STATUS   ROLES           AGE   VERSION
mokka-dra-control-plane   Ready    control-plane   32s   v1.35.0
mokka-dra-worker          Ready    <none>          22s   v1.35.0
mokka-dra-worker2         Ready    <none>          22s   v1.35.0
```

```bash
kubectl explain deviceclass --api-version=resource.k8s.io/v1
```

```text
GROUP:      resource.k8s.io
KIND:       DeviceClass
VERSION:    v1
```

### 安装 Mokka 和两个 DRA 驱动

**先启动 Mokka。** [模拟配置](mokka-b200.values.yaml) 在每台 worker 上提供 8 张 B200、8 张单口 CX7 和 2 张双口 BlueField-3。先确认模拟拓扑可用，再启动读取这份拓扑的驱动。

```bash
helm install nvml-mock oci://ghcr.io/nvidia/k8s-test-infra/chart/nvml-mock \
  --version 0.10.0 --namespace mokka --create-namespace \
  -f mokka-b200.values.yaml --wait --timeout 120s
kubectl -n mokka rollout status ds/nvml-mock --timeout=120s
```

```text
daemon set "nvml-mock" successfully rolled out
```

**确认 GPU 型号和显存。** 在 Mokka Pod 中运行 `nvidia-smi`，查看一台 worker 上的模拟 GPU。

```bash
kubectl -n mokka exec ds/nvml-mock -- nvidia-smi
```

本次输出共 8 张 NVIDIA B200，每张显存为 184320 MiB（180 GiB）。下面节选 GPU 0 和 GPU 7。

```text
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 580.65.06              Driver Version: 580.65.06      CUDA Version: 13.0     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA B200                    On  |   00000000:1A:00.0 Off |                    0 |
| N/A   35C    P0            130W / 1000W |       0MiB / 184320MiB |     25%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+
...
|   7  NVIDIA B200                    On  |   00000000:DA:00.0 Off |                    0 |
| N/A   35C    P0            130W / 1000W |       0MiB / 184320MiB |     35%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+
```

**检查模拟拓扑。** 接着查看 GPU 与网卡的连接关系。

```bash
kubectl -n mokka exec ds/nvml-mock -- nvidia-smi topo -m
```

两台 worker 的实测拓扑一致。下表节选 GPU0、8 个 CX7 计算端口和 NUMA Affinity 列，省略的 NIC0～NIC3 属于两张 BlueField-3。

```text
      GPU0  NIC4  NIC5  NIC6  NIC7  NIC8  NIC9  NIC10 NIC11 NUMA
GPU0  X     PXB   NODE  NODE  NODE  SYS   SYS   SYS   SYS   0
GPU1  NV18  NODE  PXB   NODE  NODE  SYS   SYS   SYS   SYS   0
GPU2  NV18  NODE  NODE  PXB   NODE  SYS   SYS   SYS   SYS   0
GPU3  NV18  NODE  NODE  NODE  PXB   SYS   SYS   SYS   SYS   0
GPU4  NV18  SYS   SYS   SYS   SYS   PXB   NODE  NODE  NODE  1
GPU5  NV18  SYS   SYS   SYS   SYS   NODE  PXB   NODE  NODE  1
GPU6  NV18  SYS   SYS   SYS   SYS   NODE  NODE  PXB   NODE  1
GPU7  NV18  SYS   SYS   SYS   SYS   NODE  NODE  NODE  PXB   1
```

- **看 GPU 互联。** 完整矩阵中，任意两张不同 GPU 的交点都是 `NV18`，表示模拟了 18 条 NVLink。`X` 表示设备自身。
- **看网卡配对。** 沿 GPU3 这一行看，NIC7（`mlx5_7`）为 `PXB`，路径经过多个 PCIe 桥。NIC4～NIC6 为 `NODE`，同属 NUMA 0，路径跨 PCIe 主桥。NIC8～NIC11 为 `SYS`，路径跨 NUMA 节点。

**安装 NVIDIA DRA 驱动。** 实验没有部署 Node Feature Discovery，手动标记两个 worker。驱动从 Mokka 的目录读取模拟 GPU，实验不使用 ComputeDomain。

```bash
kubectl label nodes mokka-dra-worker mokka-dra-worker2 nvidia.com/gpu.present=true --overwrite
helm repo add nvidia https://helm.ngc.nvidia.com/nvidia
helm repo update nvidia
helm install nvidia-dra-driver nvidia/dra-driver-nvidia-gpu \
  --version 0.5.0 --namespace nvidia --create-namespace \
  --set nvidiaDriverRoot=/var/lib/nvml-mock/driver \
  --set gpuResourcesEnabledOverride=true \
  --set resources.computeDomains.enabled=false \
  --wait --timeout 180s
kubectl -n nvidia rollout status ds/dra-driver-nvidia-gpu-kubelet-plugin --timeout=180s
```

```text
daemon set "dra-driver-nvidia-gpu-kubelet-plugin" successfully rolled out
```

**安装 dranet。** [驱动配置](dranet.values.yaml) 让 dranet 读取模拟的 `/sys`，发布 CX7 和 BlueField-3 两种网卡。接下来用两个 DeviceClass 筛选同一份设备清单。

```bash
helm install dranet oci://registry.k8s.io/networking/charts/dranet \
  --version v1.5.0 --namespace dranet --create-namespace \
  -f dranet.values.yaml --wait --timeout 180s
kubectl -n dranet rollout status ds/dranet --timeout=180s
kubectl apply -f manifests/dranet-deviceclass.yaml -f manifests/cx7-classes.yaml
```

```text
daemon set "dranet" successfully rolled out
deviceclass.resource.k8s.io/dranet created
deviceclass.resource.k8s.io/cx7-compute created
```

### 检查设备清单

```bash
kubectl get deviceclass
kubectl get resourceslices -o json | jq -r '
  [.items[].spec | select(.nodeName | startswith("mokka-dra-worker"))]
  | group_by([.nodeName,.driver])[]
  | [.[0].nodeName, .[0].driver, ([.[].devices[]?] | length)] | @tsv'
```

每台 worker 的预期输出如下。

```text
mokka-dra-worker     dra.net         12
mokka-dra-worker     gpu.nvidia.com  8
mokka-dra-worker2    dra.net         12
mokka-dra-worker2    gpu.nvidia.com  8
```

上面的命令按驱动分组，所以每台 worker 只有一行 `dra.net`。同一批端口按 DeviceClass 筛选，预期结果如下。

| DeviceClass                                 | 匹配条件               | 每节点端口数 |
| ------------------------------------------- | ------------------ | -----: |
| [dranet](manifests/dranet-deviceclass.yaml) | `dra.net` 发布的全部端口  |     12 |
| [cx7-compute](manifests/cx7-classes.yaml)   | 其中支持 RDMA 的 CX7 端口 |      8 |

**这 8 个计算端口已经包含在 12 个端口中。** 匹配数量包含已分配的设备。BlueField-3 的型号也含有 `ConnectX-7`，所以计算网卡类精确匹配完整型号 `MT2910 Family [ConnectX-7]`。

后续实验使用 `cx7-compute`，不会选中存储和管理端口。其他 Pod 仍可通过 `dranet` 申请这些端口。如果需要为宿主机保留它们，应在驱动发布前过滤。

## 实战一：申请一张 B200

### 快速申请并查看 GPU

在实验目录执行以下命令，创建一个只申请一张 B200 的 Pod。

```bash
kubectl apply -f manifests/b200-demo/
kubectl wait --for=condition=Ready pod/training-pod --timeout=180s
kubectl exec training-pod -- nvidia-smi -L
```

```text
deviceclass.resource.k8s.io/b200.gpu.nvidia.com created
pod/training-pod created
resourceclaimtemplate.resource.k8s.io/b200-template created
pod/training-pod condition met
GPU 0: NVIDIA B200 (UUID: GPU-b2000000-0000-0000-0000-000000000003)
```

容器里应只看到一张 B200。每次分配的卡可能不同，记下本次输出的 UUID，稍后核对。

### 这次申请涉及哪些资源？

刚才的目录里只有三份 YAML。加上驱动发布的设备清单和控制器生成的申请，一共涉及五种资源。

| 资源                    | 本次由谁创建         | 作用             |
| --------------------- | -------------- | -------------- |
| ResourceSlice         | NVIDIA DRA 驱动  | 列出节点上的 GPU 和属性 |
| DeviceClass           | 我们手动创建         | 筛选 B200        |
| ResourceClaimTemplate | 我们手动创建         | 声明需要一张卡        |
| Pod                   | 我们手动创建         | 指定哪个容器使用这张卡    |
| ResourceClaim         | Kubernetes 控制器 | 保存本次申请和分配结果    |

ResourceSlice 和 DeviceClass 是集群级资源。模板、Pod 和生成的 Claim 都在 `default` 命名空间。

### 三份 YAML 怎么写？

#### 1. DeviceClass 选哪种卡？

先从驱动发布的 ResourceSlice 中取一张卡，看看有哪些属性可以用来筛选。

```bash
kubectl get resourceslices --field-selector spec.driver=gpu.nvidia.com -o json |
  jq 'first(.items[].spec.devices[]? | {name, type: .attributes.type.string,
      productName: .attributes.productName.string})'
```

```json
{
  "name": "gpu-3",
  "type": "gpu",
  "productName": "NVIDIA B200"
}
```

`first()` 只取查询结果中的第一张卡，用来查看属性。Pod 实际分到哪张卡，要看 ResourceClaim 的分配结果。

[设备类](manifests/b200-demo/b200.gpu.nvidia.com.yaml) 的名字可以自定。下面的 CEL 表达式要求设备由 NVIDIA GPU 驱动发布，类型为 `gpu`，型号为 `NVIDIA B200`。清单中未带前缀的属性在 CEL 中通过驱动名 `gpu.nvidia.com` 读取。

```yaml
apiVersion: resource.k8s.io/v1
kind: DeviceClass
metadata:
  name: b200.gpu.nvidia.com
spec:
  selectors:
    - cel:
        expression: >-
          device.driver == 'gpu.nvidia.com' &&
          device.attributes['gpu.nvidia.com'].type == 'gpu' &&
          device.attributes['gpu.nvidia.com'].productName == 'NVIDIA B200'
```

#### 2. ResourceClaimTemplate 申请几张卡？

[模板](manifests/b200-demo/resourceclaimtemplates.yaml) 中的 `deviceClassName` 填上一步的设备类名称，`count` 填数量。`card` 是这条请求的名字，稍后会出现在分配结果中。

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: b200-template
spec:
  spec:
    devices:
      requests:
        - name: card
          exactly:
            deviceClassName: b200.gpu.nvidia.com
            count: 1
```

这里有两层 `spec`。外层属于模板，内层会成为生成的 ResourceClaim 的 `spec`。

#### 3. Pod 里的哪个容器使用这张卡？

[Pod](manifests/b200-demo/pod.yaml) 通过 `resourceClaimTemplateName` 引用模板，给这份申请取一个 Pod 内的别名 `accelerator`。容器的 `resources.claims` 必须引用同一个别名。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: training-pod
spec:
  resourceClaims:
    - name: accelerator
      resourceClaimTemplateName: b200-template
  containers:
    - name: pytorch
      image: debian:bookworm-slim
      command: ["sleep", "infinity"]
      resources:
        claims:
          - name: accelerator
```

### ResourceClaim 是谁创建的？谁选了这张卡？

看到 Pod 引用模板后，kube-controller-manager 中的资源申请控制器为它创建一份 ResourceClaim，并把实际名称写回 Pod 状态。用 Pod 内的别名找到这份申请。

```bash
claim=$(kubectl get pod training-pod -o json |
  jq -r '.status.resourceClaimStatuses[] | select(.name == "accelerator") | .resourceClaimName')
kubectl get resourceclaim "$claim" -o yaml
```

本次输出节选如下。重新创建 Pod 后，Claim 名称的随机后缀和分配结果可能不同。

```yaml
metadata:
  name: training-pod-accelerator-q5ccj
  ownerReferences:
    - kind: Pod
      name: training-pod
spec:
  devices:
    requests:
      - name: card
        exactly:
          deviceClassName: b200.gpu.nvidia.com
          count: 1
status:
  allocation:
    devices:
      results:
        - request: card
          driver: gpu.nvidia.com
          pool: mokka-dra-worker2
          device: gpu-3
  reservedFor:
    - resource: pods
      name: training-pod
```

- **申请了什么？** 控制器从模板复制了 `spec.devices.requests`。其中 `card` 请求一张 B200。
- **分到了哪张卡？** kube-scheduler 将结果写入 `status.allocation.devices.results`。`request: card` 对应上面的请求，本次选中 `mokka-dra-worker2` 上的 `gpu-3`。
- **为什么出现两次 `training-pod`？** `ownerReferences` 记录归属，删除这个 Pod 后，系统会回收它的 Claim。`reservedFor` 记录这份申请为哪些 Pod 预留。下一节共享 GPU 时，这里会出现两个 Pod。

### 容器里看到的是调度器选中的卡吗？

Claim 里写的是 `gpu-3`，容器里显示的却是 `GPU 0`。容器会给可见的 GPU 重新编号，所以要用 **UUID** 核对。Claim 记录了设备的位置，UUID 则在驱动发布的 ResourceSlice 里。

#### 1. 从 Claim 找到设备

沿用上一步的 `$claim`，取出请求 `card` 的分配记录，保存在变量 `gpu` 中。

```bash
gpu=$(kubectl get resourceclaim "$claim" -o json |
  jq -c '.status.allocation.devices.results[] | select(.request == "card")')
echo "$gpu" | jq '{driver, pool, device}'
```

```json
{
  "driver": "gpu.nvidia.com",
  "pool": "mokka-dra-worker2",
  "device": "gpu-3"
}
```

#### 2. 在 ResourceSlice 中找到 UUID

两台 worker 都可能有 `gpu-3`。先用 `driver` 和 `pool` 找到对应资源池的所有 ResourceSlice，再用 `device` 找到池中的那张卡。

| Claim 分配记录 | ResourceSlice 对应字段 | 本次取值 |
| --- | --- | --- |
| `driver` | `spec.driver` | `gpu.nvidia.com` |
| `pool` | `spec.pool.name` | `mokka-dra-worker2` |
| `device` | `spec.devices[].name` | `gpu-3` |

对照上表看这段 ResourceSlice。这里的资源池恰好与节点同名，查询时仍按 `spec.pool.name` 匹配。

```yaml
spec:
  driver: gpu.nvidia.com
  pool:
    name: mokka-dra-worker2
  devices:
    - name: gpu-3
      attributes:
        uuid:
          string: GPU-b2000000-0000-0000-0000-000000000003
```

下面的 `--argjson gpu "$gpu"` 把第一步的分配记录传给 jq。三个 `select` 依次匹配表中的三行，最后读取这张卡的 UUID。

```bash
kubectl get resourceslices -o json | jq -r --argjson gpu "$gpu" '
  .items[].spec
  | select(.driver == $gpu.driver)
  | select(.pool.name == $gpu.pool)
  | .devices[]?
  | select(.name == $gpu.device)
  | .attributes.uuid.string'
```

```text
GPU-b2000000-0000-0000-0000-000000000003
```

#### 3. 核对容器里的 UUID

进入容器查看实际可见的卡。

```bash
kubectl exec training-pod -- nvidia-smi -L
```

```text
GPU 0: NVIDIA B200 (UUID: GPU-b2000000-0000-0000-0000-000000000003)
```

**两个 UUID 一致。** 本次容器里的 `GPU 0` 就是 `mokka-dra-worker2` 上的 `gpu-3`。

### GPU 如何通过 CDI 进入容器？

调度器把分配结果写入 Claim 后，容器运行时还需要知道要添加哪些设备文件、挂载和环境变量。**CDI（Container Device Interface，容器设备接口）** 用节点上的配置文件描述这些内容。

1. **NVIDIA DRA 插件生成配置。** kubelet 调用 `NodePrepareResources` 时，插件为本次 Claim 生成 CDI 文件，并返回设备标识，例如 `k8s.gpu.nvidia.com/claim=<Claim UID>-gpu-4`。
2. **kubelet 传递标识。** 创建容器时，kubelet 通过 CRI 的 `CreateContainer` 请求将 CDI 设备标识传给 containerd。
3. **containerd 应用配置。** containerd 按标识找到对应的 CDI 条目，把 `containerEdits` 写入 OCI 运行时配置，再由底层运行时启动容器。

在删除 Pod 前，可以用 Claim 的 UID 找到对应的 CDI 文件。kind 的节点本身是 Docker 容器，所以这里用 `docker exec` 查看节点目录。

```bash
pod=training-pod
node=$(kubectl get pod "$pod" -o jsonpath='{.spec.nodeName}')
claim=$(kubectl get pod "$pod" -o jsonpath='{.status.resourceClaimStatuses[0].resourceClaimName}')
claim_uid=$(kubectl get resourceclaim "$claim" -o jsonpath='{.metadata.uid}')
docker exec "$node" head -n 9 "/var/run/cdi/k8s.gpu.nvidia.com-claim_${claim_uid}.yaml"
```

下面是重新创建 `training-pod` 后的实测输出。这次分配到 `mokka-dra-worker2` 上的 `gpu-4`，前一次是 `gpu-3`。

```yaml
---
cdiVersion: 0.5.0
kind: k8s.gpu.nvidia.com/claim
devices:
  - name: 18155ca7-3343-4502-a623-60c7451cae24-gpu-4
    containerEdits:
      deviceNodes:
        - path: /dev/nvidia4
          hostPath: /var/lib/nvml-mock/driver/dev/nvidia4
```

- `name` 由 Claim UID 和设备名 `gpu-4` 组成。这里的 UID 标识这次申请，GPU UUID 标识显卡。
- `hostPath` 是 Mokka 在节点上模拟的设备路径，`path` 是容器内的设备路径。

```bash
kubectl exec training-pod -- nvidia-smi -L
```

```text
GPU 0: NVIDIA B200 (UUID: GPU-b2000000-0000-0000-0000-000000000004)
```

容器只看到这一张卡，因此 `nvidia-smi` 将它列为 `GPU 0`，对应的设备文件仍是 `/dev/nvidia4`。

### 从 Pod 申请到 GPU 回收

沿用刚才的 `gpu-4`，按图从上往下看。左栏标出执行者，橙色行是你在终端执行的操作，右栏说明每一步调用谁、更新什么。

![实验者提交清单，资源申请控制器创建 Claim，调度器选卡，kubelet 调用 NVIDIA DRA 插件准备设备，containerd 应用 CDI 配置。删除 Pod 后，插件清理 CDI 文件，控制器回收 Claim。](docs/assets/dra-gpu-lifecycle.svg)

图中的 Claim 由模板生成，随 Pod 回收。实战二会直接创建独立 Claim，让两个 Pod 共用同一张卡。

### 释放单卡，保留设备类

删除 `training-pod` 后，控制器会回收为它生成的 Claim。后续实验还要用到 `b200.gpu.nvidia.com`，这里保留该设备类。

```bash
kubectl delete pod training-pod --timeout=120s
kubectl get resourceclaims
```

## 实战二：两个 Pod 共享一张 B200

假设推理服务和视频预处理服务各运行在一个 Pod 里，两者要使用同一张 GPU。如果沿用实战一的写法，两个 Pod 即使引用同一个 `b200-template`，控制器也会创建两份 Claim。要让它们共用一次分配，可以先创建一份独立的 ResourceClaim。

### 两个 Pod 引用同一份申请

[完整清单](manifests/b200-shared-pods.yaml) 包含一份 `shared-b200` 和两个 Pod。Claim 只请求一张卡，两个 Pod 的 `spec` 都包含下面这段配置。

```yaml
resourceClaims:
  - name: gpu
    resourceClaimName: shared-b200
```

`gpu` 是 Pod 内的别名，供容器的 `resources.claims[].name` 引用。**决定跨 Pod 共享的是同一命名空间下的 `resourceClaimName: shared-b200`**。如果两个容器在同一个 Pod 内，让它们都引用这个别名即可。

```bash
kubectl apply -f manifests/b200-demo/b200.gpu.nvidia.com.yaml
kubectl apply -f manifests/b200-shared-pods.yaml
kubectl wait --for=condition=Ready pod/gpu-a pod/gpu-b --timeout=180s
```

```text
deviceclass.resource.k8s.io/b200.gpu.nvidia.com unchanged
resourceclaim.resource.k8s.io/shared-b200 created
pod/gpu-a created
pod/gpu-b created
pod/gpu-a condition met
pod/gpu-b condition met
```

### 验证一张卡有两个使用者

**1. 看两个 Pod 是否在同一节点。** 以下只保留关键列。

```bash
kubectl get pod gpu-a gpu-b -o wide
```

```text
NAME    READY   STATUS    NODE
gpu-a   1/1     Running   mokka-dra-worker
gpu-b   1/1     Running   mokka-dra-worker
```

**2. 看同一份 Claim 分了几张卡、供谁使用。**

```bash
kubectl get resourceclaim shared-b200 -o json | jq '{
  devices: .status.allocation.devices.results,
  pods: [.status.reservedFor[].name] | sort
}'
```

```json
{
  "devices": [
    {
      "device": "gpu-3",
      "driver": "gpu.nvidia.com",
      "pool": "mokka-dra-worker",
      "request": "card"
    }
  ],
  "pods": [
    "gpu-a",
    "gpu-b"
  ]
}
```

`devices` 只有一条分配记录，`pods` 列出了 `reservedFor` 中的两个 Pod。这说明它们共用 `mokka-dra-worker` 上的 `gpu-3`。

**3. 核对两个容器看到的 GPU。**

```bash
kubectl exec gpu-a -- nvidia-smi -L
kubectl exec gpu-b -- nvidia-smi -L
```

```text
GPU 0: NVIDIA B200 (UUID: GPU-b2000000-0000-0000-0000-000000000003)
GPU 0: NVIDIA B200 (UUID: GPU-b2000000-0000-0000-0000-000000000003)
```

**为什么还要核对节点和 Claim？** 实战一的卡在 `mokka-dra-worker2`，本次在 `mokka-dra-worker`，两张模拟卡却有相同的 UUID。只比较 UUID 无法确认跨 Pod 共享。

共享 Claim 允许两个 Pod 访问同一张卡，不会为每个 Pod 划分一半显存或算力。本实验只验证设备可见性，无法测量并发运行时的资源竞争。参见 [Kubernetes DRA 设备共享说明](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/)。

### 删除 Pod 后，卡还在吗？

```bash
kubectl delete pod gpu-a --timeout=120s
kubectl get resourceclaim shared-b200 -o yaml
kubectl exec gpu-b -- nvidia-smi -L
```

删除 `gpu-a` 后，`shared-b200` 的 `reservedFor` 从两个 Pod 减到一个，`allocation` 仍指向同一张卡。以下是本次 Claim 的状态节选。

```yaml
status:
  allocation:
    devices:
      results:
        - device: gpu-3
          driver: gpu.nvidia.com
          pool: mokka-dra-worker
          request: card
  reservedFor:
    - name: gpu-b
      resource: pods
```

`gpu-b` 仍能看到这张 B200，UUID 与删除前一致。

```text
GPU 0: NVIDIA B200 (UUID: GPU-b2000000-0000-0000-0000-000000000003)
```

接着删除最后一个使用者，检查独立 Claim 是否仍保留分配。

```bash
kubectl delete pod gpu-b --timeout=120s
kubectl get resourceclaim shared-b200 -o yaml
```

两个 Pod 都删除后，独立 Claim 仍保留 `status.allocation`。此时可以让新 Pod 引用它继续使用原卡。做后续实验前，删除这份 Claim 释放 GPU。

```bash
kubectl delete resourceclaim shared-b200 --timeout=120s
```

## 实战三：让 GPU 和网卡共享 PCIe 根

上一节只关心 GPU 的型号。现在任务要通过 RDMA 和其他节点交换数据，除了申请一张 GPU，还需要一个计算网口。即使两者在同一台机器上，通信路径也可能不同。

### 先看 NUMA，再看 PCIe Root

以 GPU0 为例，假设 8 个计算网口都空闲。

1. **同 NUMA**。GPU0 属于 NUMA 0。要求网卡也在 NUMA 0，就剩下 `mlx5_4` 到 `mlx5_7` 四个候选端口。
2. **同 PCIe Root**。这四个端口连接到不同的 PCIe 根。只有 `mlx5_4` 与 GPU0 共享 `pci0000:10`，因此只剩这一对。

GPU0 和 `mlx5_4` 只是其中一组。下面的 Claim 用两条 `matchAttribute` 约束要求 GPU 和网卡的 `numaNode` 和 `pcieRoot` 分别相等。调度器在绑定 Pod 前选择一组同时满足这两个条件的空闲设备。

### 把两个请求写进同一份 Claim

[完整清单](manifests/gpu-nic-numa.yaml) 包含模板和 Pod。下面是模板的 `spec.spec.devices` 部分。

```yaml
requests:
  - name: gpu
    exactly:
      deviceClassName: gpu.nvidia.com
      count: 1
  - name: nic
    exactly:
      deviceClassName: cx7-compute
      count: 1
      selectors:
        - cel:
            expression: 'device.attributes["dra.net"].rdma == true'
constraints:
  - requests: [gpu, nic]
    matchAttribute: resource.kubernetes.io/numaNode
  - requests: [gpu, nic]
    matchAttribute: resource.kubernetes.io/pcieRoot
```

三类条件依次回答三个问题。

1. **哪些设备可以选？** `deviceClassName` 选择候选设备。这里使用通用 GPU 类，集群中所有 GPU 都是 B200。
2. **这次任务还有什么要求？** 请求的 `selectors` 与类的选择器必须同时成立。这里的 RDMA 条件在 `cx7-compute` 中已有，清单保留它用于演示请求级筛选。
3. **哪两台设备能组成一对？** 两条 `matchAttribute` 都必须满足。任意一端缺少公共属性，也无法配对。

| 候选组合          | NUMA  | PCIe 根                      | 调度结果     |
| ------------- | ----- | --------------------------- | -------- |
| GPU0 + mlx5_4 | 0 / 0 | `pci0000:10` / `pci0000:10` | 通过       |
| GPU0 + mlx5_5 | 0 / 0 | `pci0000:10` / `pci0000:20` | PCIe 根不同 |
| GPU0 + mlx5_8 | 0 / 1 | `pci0000:10` / `pci0000:80` | 两项都不满足   |

### 提交请求并核对设备

```bash
kubectl apply -f manifests/gpu-nic-numa.yaml
kubectl wait --for=condition=Ready pod/gpu-nic-numa --timeout=180s
kubectl exec gpu-nic-numa -- nvidia-smi -L
kubectl exec gpu-nic-numa -- ls /dev/infiniband
```

```text
GPU 0: NVIDIA B200 (UUID: GPU-b2000000-0000-0000-0000-000000000003)
rdma_cm
uverbs7
```

#### 1. 看 Claim 分到了哪两台设备

```bash
claim=$(kubectl get pod gpu-nic-numa -o jsonpath='{.status.resourceClaimStatuses[0].resourceClaimName}')
kubectl get resourceclaim "$claim" -o json |
  jq -r '.status.allocation.devices.results[] | [.request, .driver, .pool, .device] | @tsv'
```

```text
gpu  gpu.nvidia.com  mokka-dra-worker2  gpu-3
nic  dra.net         mokka-dra-worker2  pci-0000-5c-00-0
```

#### 2. 核对 NUMA 和 PCIe Root

在本实验中，每个驱动在每台 worker 上只有一个同名资源池。先限定节点，再从该节点的设备清单中找出上面两个设备名。复现实验时按自己的分配结果替换这两个名字。

```bash
node=$(kubectl -n default get pod gpu-nic-numa -o jsonpath='{.spec.nodeName}')
kubectl get resourceslices --field-selector "spec.nodeName=$node" -o json |
  jq -r '.items[].spec.devices[]?
    | select(.name == "gpu-3" or .name == "pci-0000-5c-00-0")
    | [.name, .attributes["dra.net/rdmaDevice"].string // "-",
       .attributes["resource.kubernetes.io/numaNode"].int,
       .attributes["resource.kubernetes.io/pcieRoot"].string] | @tsv'
```

```text
pci-0000-5c-00-0  mlx5_7  0  pci0000:50
gpu-3             -       0  pci0000:50
```

四列依次为设备名、RDMA 名称、NUMA 编号和 PCIe Root。**GPU `gpu-3` 和网卡 `mlx5_7` 同属 NUMA 0，PCIe Root 均为 `pci0000:50`**，两条 `matchAttribute` 约束都满足。

## 实战四：申请整机计算资源

[整机清单](manifests/b200-full-node.yaml) 将 GPU 和计算网卡的 `count` 都设为 8。每个 NUMA 域只有 4 张 GPU，因此这次移除跨请求的同 NUMA、同根约束。两个请求仍属于同一份 Claim，Pod 必须在一台 worker 上拿齐本地设备。

### 1. 先腾出一台 worker

保留实战三的 `gpu-nic-numa`，检查前两个实验是否还有 Pod 或独立 Claim 占用 GPU。

```bash
kubectl get pods -o wide
kubectl get resourceclaims
```

这次第一次提交整机 Pod 时，两个节点各有一张卡被占用。

| 节点 | 占用设备的 Pod | 空闲 B200 | 空闲 CX7 |
| --- | --- | ---: | ---: |
| mokka-dra-worker | gpu-b | 7 | 8 |
| mokka-dra-worker2 | gpu-nic-numa | 7 | 7 |

**集群还有 14 张空闲 GPU，但没有一台 worker 能一次提供 8 张。** 如果确认实战一、二已经结束，执行以下命令清理遗留资源。只删除共享 Pod，独立 Claim `shared-b200` 仍会保留那张卡。

```bash
kubectl delete pod training-pod gpu-a gpu-b --ignore-not-found --timeout=120s
kubectl delete resourceclaim shared-b200 --ignore-not-found --timeout=120s
```

### 2. 提交整机申请

如果 `b200-full-node` 已经处于 `Pending`，释放设备后调度器会自动重试，可以跳过这两条创建命令。

```bash
kubectl apply -f manifests/b200-demo/b200.gpu.nvidia.com.yaml
kubectl apply -f manifests/b200-full-node.yaml
```

```text
deviceclass.resource.k8s.io/b200.gpu.nvidia.com unchanged
resourceclaimtemplate.resource.k8s.io/b200-full-node created
pod/b200-full-node created
```

```bash
kubectl wait --for=condition=Ready pod/b200-full-node --timeout=180s
kubectl get pods -o wide
```

本次重新执行 `apply` 时，模板显示 `configured`，Pod 显示 `unchanged`。以下只保留就绪状态和节点信息。

```text
pod/b200-full-node condition met
NAME             READY   STATUS    NODE
b200-full-node   1/1     Running   mokka-dra-worker
gpu-nic-numa     1/1     Running   mokka-dra-worker2
```

如果等待时没有输出，可以另开终端查看调度事件。

```bash
kubectl get events --field-selector involvedObject.name=b200-full-node --sort-by=.metadata.creationTimestamp
```

本次事件节选中，第一条记录了两台 worker 都无法满足申请。释放共享卡后，同一个 Pod 成功调度到 `mokka-dra-worker`。

```text
FailedScheduling  ... 2 cannot allocate all claims ...
Scheduled         Successfully assigned default/b200-full-node to mokka-dra-worker
```

### 3. 核对 8 张 GPU 和 8 个计算端口

```bash
full_claim=$(kubectl get pod b200-full-node -o jsonpath='{.status.resourceClaimStatuses[0].resourceClaimName}')
kubectl get resourceclaim "$full_claim" -o json |
  jq '.status.allocation.devices.results | group_by(.request) |
      map({pool:.[0].pool,request:.[0].request,count:length,devices:map(.device)})'
```

两个请求的 `pool` 都是 `mokka-dra-worker`。下面将设备列表压缩排版，保留原始顺序。

```json
[
  {
    "pool": "mokka-dra-worker",
    "request": "compute",
    "count": 8,
    "devices": [
      "pci-0000-1c-00-0", "pci-0000-2c-00-0",
      "pci-0000-4c-00-0", "pci-0000-5c-00-0",
      "pci-0000-8c-00-0", "pci-0000-9c-00-0",
      "pci-0000-cc-00-0", "pci-0000-dc-00-0"
    ]
  },
  {
    "pool": "mokka-dra-worker",
    "request": "gpu",
    "count": 8,
    "devices": [
      "gpu-3", "gpu-4", "gpu-5", "gpu-7",
      "gpu-0", "gpu-6", "gpu-1", "gpu-2"
    ]
  }
]
```

### 4. 查看容器内的设备

```bash
kubectl exec b200-full-node -- nvidia-smi -L
kubectl exec b200-full-node -- ls /dev/infiniband
```

本次输出节选如下，省略中间六行 GPU 信息。

```text
GPU 0: NVIDIA B200 (UUID: GPU-b2000000-0000-0000-0000-000000000000)
...
GPU 7: NVIDIA B200 (UUID: GPU-b2000000-0000-0000-0000-000000000007)
rdma_cm
uverbs10
uverbs11
uverbs4
uverbs5
uverbs6
uverbs7
uverbs8
uverbs9
```

本次容器可见 **8 张 B200**，以及 `rdma_cm` 和 `uverbs4`～`uverbs11`。对照该节点的 ResourceSlice，Claim 中的 8 个网卡设备名与 8 个 CX7 端口一一对应，4 个 BlueField-3 端口均未分配给这个 Pod。

这里的“整机”仅指占用该节点全部 GPU 和计算网卡。其他工作负载仍可使用剩余的 CPU 和内存。

### 5. 删除整机 Pod，确认设备释放

先记下自动生成的 Claim 名称。它的 `ownerReferences` 指向 `b200-full-node`，删除 Pod 后，Kubernetes 会自动回收这份 Claim。

```bash
full_claim=$(kubectl get pod b200-full-node -o jsonpath='{.status.resourceClaimStatuses[0].resourceClaimName}')
kubectl delete pod b200-full-node --timeout=120s
kubectl wait --for=delete "resourceclaim/$full_claim" --timeout=120s
kubectl get pods,resourceclaims
```

确认整机 Pod 和对应的 Claim 都已消失。实战三的 `gpu-nic-numa` 及其 Claim 仍保留，整机模板也可以继续复用。

如果已安装 [kubectl-dra](https://github.com/kphatak/kubectl-dra#install)，还可以查看设备释放前后的变化。

```bash
kubectl dra nodes
```

按本次实验的节点分布，若没有其他任务占用设备，`mokka-dra-worker` 释放 8 张 B200 和 8 个 CX7 端口后，预计 `ALLOCATED` 从 16 降到 0，`FREE` 从 4 增至 20。

## 排障：从 Pod 状态确定检查顺序

推荐使用 [kubectl-dra](https://github.com/kphatak/kubectl-dra#install) 排查设备分配问题。这是一个只读的 kubectl 插件。从 [Releases](https://github.com/kphatak/kubectl-dra/releases) 下载对应平台的压缩包，解压后将 `kubectl-dra` 放到 `PATH` 中。

### Pod 一直 Pending，卡在哪一步？

以实战三为例，先看 Pod 事件，再用 `why` 检查 Claim 的分配状态。排查整机实验时，把 Pod 名换成 `b200-full-node`。

```bash
kubectl describe pod gpu-nic-numa -n default
kubectl dra why pod/gpu-nic-numa -n default
```

如果 Claim 尚未分配，重点看哪一步过滤掉了候选设备。若已经显示 `ALLOCATED`，设备已分配，继续查看 Pod 事件中的设备准备或容器启动错误。

### 哪些设备还空闲？谁占用了它们？

```bash
# 按节点汇总设备数量和占用情况
kubectl dra nodes

# 按 DeviceClass 查看计算网卡的状态和属性
kubectl dra devices --class cx7-compute -o wide

# 从 Pod 追踪到 Claim 和具体设备
kubectl dra map -n default
```

实战四中，`mokka-dra-worker` 有 20 个设备，`ALLOCATED` 为 16，`FREE` 为 4。剩下的 4 个是 BlueField-3 端口。判断还有多少计算网卡可用，要看 `cx7-compute` 的筛选结果。

### 常见问题

| 现象                                        | 先查什么                                                                    |
| ----------------------------------------- | ----------------------------------------------------------------------- |
| 找不到 `resource.k8s.io/v1`                  | 用 `kubectl api-versions` 核对服务端 API 和当前上下文。DeviceClass 是 Kubernetes 内置资源 |
| Pod 没有对应的 Claim                           | 检查 Pod 引用的模板或独立 Claim 是否在同一命名空间，容器引用的别名是否匹配                             |
| Claim 未分配，出现 `cannot allocate all claims` | 先检查驱动发布数量，再依次检查类选择器、请求选择器、公共属性和已有占用                                     |
| 整机 Pod 一直 Pending                         | 逐节点检查空闲设备。两台各剩 4 张 GPU 时，整机申请仍无法满足                                      |
| 已分配，出现 `FailedPrepareDynamicResources`    | 检查目标节点驱动注册、设备库存和 kubelet 事件。切换模拟拓扑后，重新验证每台 worker 的 8 个计算端口             |
| 容器中 `nvidia-smi` 缺少 `libdl.so.2`          | 核对镜像的 glibc 环境。示例使用 `debian:bookworm-slim`                              |

## 清理实验资源

确认当前上下文为 `kind-mokka-dra`，只删除本轮创建的对象。先删除 Pod、独立 Claim 和模板，再删除专用 GPU 类。以下命令保留集群、驱动和计算网类，便于重做实验。

```bash
kind get clusters
kubectl config current-context
```

```bash
kubectl delete pod training-pod gpu-a gpu-b gpu-nic-numa b200-full-node --ignore-not-found --timeout=120s
kubectl delete resourceclaim shared-b200 --ignore-not-found --timeout=120s
kubectl delete resourceclaimtemplate b200-template gpu-nic-numa b200-full-node --ignore-not-found
kubectl get resourceclaims
kubectl delete deviceclass b200.gpu.nvidia.com --ignore-not-found
```

仅当集群由本轮创建且不再需要其中任何数据时，执行 `kind delete cluster --name mokka-dra`，再用 `kind get clusters` 确认删除。

## 参考资料

- [CNCF · Container Device Interface（CDI）规范](https://github.com/cncf-tags/container-device-interface/blob/main/SPEC.md)
- [NVIDIA Container Toolkit · CDI 支持与配置](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/cdi-support.html)
- [Kubernetes 1.35 官方文档 · 动态资源分配（DRA）](https://v1-35.docs.kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/)
- [NVIDIA Mokka · 在 kind 中部署 NVIDIA DRA 驱动](https://nvidia.github.io/k8s-test-infra/guides/dra/)
- [NVIDIA Mokka v0.10.0 · B200 模拟配置](https://github.com/NVIDIA/k8s-test-infra/blob/v0.10.0/deployments/nvml-mock/helm/nvml-mock/profiles/b200.yaml)
- [NVIDIA GPU DRA 驱动 · 申请整卡与按型号筛选](https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/guides/gpu-allocation/allocating-gpus/)
- [Kubernetes SIG Network · DRANET v1.5.0](https://github.com/kubernetes-sigs/dranet/blob/v1.5.0/README.md)
- [NVIDIA DGX B200 用户指南 · 系统架构与网络配置](https://docs.nvidia.com/dgx/dgxb200-user-guide/introduction-to-dgxb200.html)
