# Kubernetes 1.37 Installer with CRI-O

Ubuntu/Debian의 새 노드에 Kubernetes **v1.37**과 CRI-O **v1.37**을 설치하는 스크립트입니다. 기존 클러스터 업그레이드·초기화 용도가 아닙니다.

| 구성 요소 | 설정 |
| --- | --- |
| Kubernetes | `v1.37` APT 저장소의 최신 패치 |
| CRI-O | `v1.37` APT 저장소의 최신 패치 |
| CNI | Cilium `1.21.0-pre.2` |
| Pod CIDR | `10.85.0.0/16` |
| CRI 소켓 | `unix:///var/run/crio/crio.sock` |

Cilium 버전은 기존 1.37 스크립트의 설정을 유지한 **사전 릴리스**입니다. 운영 적용 전 [Cilium 호환성 문서](https://docs.cilium.io/en/stable/network/kubernetes/compatibility/)와 실제 환경에서 동작을 확인하세요. 설치에는 지정한 APT 저장소 및 Cilium 릴리스에 접근할 수 있어야 합니다.

## 파일 구성

- `k8s-v1_37.sh`: 컨트롤 플레인 설치, `kubeadm init`, Cilium 설치.
- `k8s-workernode-setup.sh`: 워커의 OS 설정, Kubernetes·CRI-O 설치, 조인 안내.

이전 버전 설치 파일, 실험용 설치 파일, 초기화 스크립트는 제거했습니다.

## 사전 준비

- systemd 및 APT를 사용하는 Ubuntu/Debian, amd64 또는 arm64 환경을 준비합니다.
- 컨트롤 플레인은 최소 CPU 2개, 메모리 2 GiB 이상을 준비하고 실제 워크로드에 맞춰 자원을 늘립니다.
- 노드마다 고유한 호스트 이름과 서로 통신 가능한 IP를 사용합니다.
- 노드/VPC 네트워크가 Pod CIDR `10.85.0.0/16` 및 기본 Service CIDR `10.96.0.0/12`와 겹치지 않아야 합니다. Pod CIDR을 바꾸려면 실행 전 `k8s-v1_37.sh`의 `POD_CIDR`을 수정합니다.
- 방화벽·보안 그룹에서 워커 → API 서버 TCP 6443, 컨트롤 플레인 → 워커 TCP 10250, Cilium VXLAN을 위한 노드 간 UDP 8472 등 필요한 통신을 허용합니다. 전체 요구 사항은 [Kubernetes 포트](https://kubernetes.io/docs/reference/networking/ports-and-protocols/)와 [Cilium 네트워크 요구 사항](https://docs.cilium.io/en/stable/operations/system_requirements/#network-requirements)을 확인합니다.
- 스크립트는 root 권한으로 패키지, swap, 커널 모듈, sysctl, 서비스를 변경합니다. swap은 재부팅 후에도 비활성화하도록 `/etc/fstab`을 수정합니다.
- 기존 `/etc/kubernetes/admin.conf` 또는 `/etc/kubernetes/kubelet.conf`가 있으면 중단합니다. 기존 노드에서 설정을 지우고 재실행하는 방식의 업그레이드는 지원하지 않습니다.

## 1. 컨트롤 플레인 구성

컨트롤 플레인으로 사용할 노드에서 실행합니다.

```bash
sudo apt-get update
sudo apt-get install -y git
git clone https://github.com/GProjectdev/Kubernetes_Installer_with_CRIO.git
cd Kubernetes_Installer_with_CRIO
sudo -i
```

`sudo -i`는 작업 디렉터리를 바꾸므로 아래 경로를 실제 clone 경로로 바꿉니다.

```bash
cd /path/to/Kubernetes_Installer_with_CRIO
bash k8s-v1_37.sh
```

스크립트는 Kubernetes·CRI-O를 설치하고 패키지를 hold한 뒤, 설치된 kubeadm과 같은 패치 버전으로 컨트롤 플레인을 초기화합니다. 이후 Helm, Cilium CLI, Cilium을 설치합니다. Cilium은 `ipam.mode=kubernetes`를 사용해 Kubernetes가 각 노드에 할당한 Pod CIDR에서 주소를 배정합니다([공식 IPAM 문서](https://docs.cilium.io/en/stable/network/concepts/ipam/kubernetes/)).

네트워크 인터페이스가 여러 개인 노드는 실행 전 `kubeadm init`에 `--apiserver-advertise-address=<워커에서 접근 가능한 컨트롤 플레인 IP>`를 추가해 주소를 명시하세요.

root 셸에서 설치 결과를 확인합니다.

```bash
export KUBECONFIG=/etc/kubernetes/admin.conf
kubectl get nodes -o wide
kubectl get pods -A
cilium status --wait
```

일반 사용자로 kubectl을 사용하려면 root 셸을 종료한 뒤 실행합니다. 이 kubeconfig는 클러스터 관리자 권한이므로 워커에 배포하지 않습니다.

```bash
exit
mkdir -p "$HOME/.kube"
sudo cp /etc/kubernetes/admin.conf "$HOME/.kube/config"
sudo chown "$(id -u):$(id -g)" "$HOME/.kube/config"
chmod 600 "$HOME/.kube/config"
kubectl get nodes
```

## 2. 워커 노드 구성

각 워커에서 실행합니다. 컨트롤 플레인과 동일하게 Kubernetes·CRI-O `v1.37`을 설치합니다. 워커 스크립트는 `kubeadm init`이나 Cilium 설치를 실행하지 않습니다.

```bash
sudo apt-get update
sudo apt-get install -y git
git clone https://github.com/GProjectdev/Kubernetes_Installer_with_CRIO.git
cd Kubernetes_Installer_with_CRIO
sudo bash k8s-workernode-setup.sh
```

이 단계에서는 CRI-O를 시작하고 kubelet 서비스를 활성화합니다. kubelet 설정과 시작은 다음 `kubeadm join` 단계에서 처리합니다.

### 조인 명령 발급: 컨트롤 플레인에서

```bash
sudo kubeadm token create --print-join-command
```

출력된 주소, 토큰, CA 인증서 해시를 사용합니다. 토큰을 README나 스크립트에 저장하지 않습니다. 토큰이 만료되면 같은 명령으로 새로 발급합니다.

### 클러스터 합류: 워커에서

발급받은 명령에 CRI-O 소켓을 추가하여 실행합니다. 아래 자리표시자는 실제 출력값으로 바꿉니다.

```bash
sudo kubeadm join <CONTROL_PLANE_IP>:6443 \
  --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH> \
  --cri-socket unix:///var/run/crio/crio.sock
```

기존 `JOIN_COMMAND` 환경변수를 통한 자동 실행은 제거했습니다. 설치와 조인을 위 두 단계로 실행합니다. Cilium 에이전트는 클러스터의 DaemonSet을 통해 합류한 워커에 배포됩니다.

### 합류 확인: 컨트롤 플레인에서

관리자 kubeconfig가 설정된 셸에서 실행합니다.

```bash
kubectl get nodes -o wide
kubectl wait --for=condition=Ready node/<WORKER_NODE_NAME> --timeout=300s
kubectl -n kube-system get pods -o wide
cilium status --wait
```

컨트롤 플레인과 워커의 Kubernetes 버전이 `v1.37.x`이고 워커가 `Ready`인지 확인합니다. 서로 다른 시점에 설치하면 저장소의 최신 패치가 달라질 수 있으므로 가능하면 같은 패치로 맞추고 [버전 차이 정책](https://kubernetes.io/releases/version-skew-policy/)을 준수합니다. 새 워커의 kubelet이 API 서버보다 최신 버전이면 조인 전에 패키지 버전을 맞춥니다.

워커가 `NotReady`이면 워커에서 `sudo systemctl status crio kubelet --no-pager`, `sudo journalctl -u kubelet -n 100 --no-pager`를 확인하고, 컨트롤 플레인에서는 Cilium Pod와 노드 간 통신을 점검합니다.

## 선택 사항: 컨트롤 플레인에 워크로드 배치

단일 노드 실습 등 필요한 경우에만 컨트롤 플레인의 taint를 제거합니다.

```bash
kubectl taint node <CONTROL_PLANE_NODE_NAME> node-role.kubernetes.io/control-plane-
```

## 검증 범위

Bash 구문과 root 권한 없이 실행할 때의 중단 동작을 확인했습니다. 실제 Linux 노드의 패키지 설치, Cilium 배포, 워커 조인은 별도 환경 검증이 필요합니다.
