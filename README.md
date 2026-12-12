# homelab

홈랩 쿠버네티스 클러스터의 플랫폼 구성을 관리하는 GitOps 저장소입니다.
Argo CD가 이 저장소의 `release` 브랜치를 읽어서 클러스터에 배포합니다.

여기에는 플랫폼(네임스페이스, 권한, 네트워크 정책, 오퍼레이터, 데이터 저장소, 관측)만 있습니다.
애플리케이션의 배포 매니페스트는 테넌트 저장소에 따로 있습니다([애플리케이션(테넌트)](#애플리케이션테넌트) 참고).

> 📖 **[위키](https://github.com/UHeeJoon/homelab/wiki)** 에 구성 요소마다 만든 배경, 동작 그림, 운영하며 겪은 장애와 해결을 정리해 두었습니다.
> [GitOps 배포 흐름](https://github.com/UHeeJoon/homelab/wiki/GitOps-배포-흐름) · [네트워크](https://github.com/UHeeJoon/homelab/wiki/네트워크-Cilium-Gateway) · [Vault·ESO](https://github.com/UHeeJoon/homelab/wiki/비밀-값-Vault-ESO) · [Longhorn](https://github.com/UHeeJoon/homelab/wiki/스토리지-Longhorn) · [Kyverno](https://github.com/UHeeJoon/homelab/wiki/Kyverno) · [Tetragon](https://github.com/UHeeJoon/homelab/wiki/Tetragon) · [플랫폼 알림](https://github.com/UHeeJoon/homelab/wiki/플랫폼-알림) · [테넌트 구조](https://github.com/UHeeJoon/homelab/wiki/테넌트-구조) · [운영 기록](https://github.com/UHeeJoon/homelab/wiki/운영-기록)

## 배포 흐름

```
main에 push → GitHub Actions (비밀 값 검사, YAML 검사) → 통과하면 release로 승격 → Argo CD가 반영
```

main에 push한다고 바로 배포되지 않습니다. 검사를 통과한 커밋만 `release`로 올라갑니다.

## 디렉터리

| 경로 | 내용 |
|---|---|
| `apps/<분류>/<이름>.yaml` | Argo CD Application. 어떤 차트나 경로를 어느 네임스페이스에 배포할지 정의 |
| `components/<분류>/<이름>/` | 실제 배포 내용. Helm values, CR, 매니페스트 |
| `bootstrap/` | Argo CD가 관리하지 않는 것. 클러스터를 처음 만들 때 직접 설치 |

`root` App이 `apps/` 아래를 전부 읽어 각 Application을 만듭니다.
Argo CD 화면에서는 AppProject(분류별 1개)로 묶어서 봅니다.

| 분류 | 구성 요소 |
|---|---|
| platform | namespaces, rbac, network-policies, storage-classes, argocd-projects, keycloak, tenant-apps |
| operators | longhorn, external-secrets, vault(자동 unseal 파드 포함), cloudnative-pg, plugin-barman-cloud, strimzi, eck, minio-operator, cert-manager, kserve-crd, kserve, argo-workflows, tetragon, tetragon-policies, kyverno, kyverno-policies |
| secrets | cluster-secret-store, 네임스페이스별 ExternalSecret, 테넌트 전용 SecretStore |
| data | minio, minio-provision(버킷·사용자 준비 Job), postgresql, mongodb, redis, kafka, elasticsearch |
| observability | kube-prometheus-stack, loki, alloy, tempo, kibana |
| networking | gateway, httproutes, lb-ipam |

차트 버전은 각 `apps/<분류>/*.yaml`의 `targetRevision`을 보면 됩니다.
Kafka, Elasticsearch, MongoDB, Kibana는 자원을 아끼려고 데이터(PVC)를 남긴 채 내려 두었습니다. 다시 올리는 방법은 각 파일의 주석에 있습니다.

## 애플리케이션(테넌트)

플랫폼을 빌려 쓰는 애플리케이션 저장소를 테넌트라고 부릅니다. `tenant-apps` App(`components/platform/tenant-apps/`)이 테넌트 저장소를 읽어 Argo CD App을 만듭니다.

| 테넌트 | 저장소 | 네임스페이스 | App이 만들어지는 방식 |
|---|---|---|---|
| `sapari` | GitLab [`sagopanda/sapari-helm-manifest`](https://gitlab.com/sagopanda/sapari-helm-manifest) (`release`) | `frontend`, `backend` | ApplicationSet `sapari-apps`가 `components/<앱>/` 폴더마다 `sapari-<앱>` |
| `kube-chatops` | GitHub `UHeeJoon/kube-chatops-deploy` (`release`) | `aiops`, `mcp`, `demo`, `mlops` | ApplicationSet `kube-chatops-apps`가 `<네임스페이스>/<앱>/` 폴더마다 `kube-chatops-<네임스페이스>-<앱>` |
| `kubescope` | GitHub `world-to-code/kube-scope` (`main`, 차트 `charts/kubescope`) | `kubescope` | App `kubescope` 하나. kube-scope 저장소 main 의 Helm 차트(`charts/kubescope`)에 이 저장소의 `components/platform/kubescope/values.yaml` 을 얹는다 |

테넌트 App은 같은 이름의 AppProject에 묶여 있어서 자기 저장소만 소스로 쓸 수 있고, 위 네임스페이스에만 배포할 수 있습니다.
클러스터 범위 리소스(Namespace, CRD, ClusterRole 등)와 ResourceQuota, LimitRange는 만들 수 없습니다.
네임스페이스 안에서 권한을 넓히는 길(ClusterRole을 묶는 RoleBinding, ServiceAccount 토큰 Secret, Kyverno 예외)은 ValidatingAdmissionPolicy `tenant-guard`(`components/platform/rbac/tenant-guard-policy.yaml`)가 막습니다.

테넌트에 네임스페이스를 추가하려면 여기서 다음을 먼저 만듭니다. 그 뒤 테넌트 저장소에 폴더를 추가하면 App은 자동으로 생깁니다.

1. `components/platform/namespaces/`에 Namespace, LimitRange, ResourceQuota
2. `components/platform/network-policies/`에 기본 차단과 기준선(`default-deny`, `platform-baseline`)
3. `components/platform/argocd-projects/projects.yaml`의 테넌트 AppProject `destinations`
4. `tenant-guard`의 네임스페이스 목록, 비밀 값을 쓰면 `components/secrets/`의 SecretStore

## 보안 장치

배포 시점과 실행 시점에 각각 확인하는 층이 있습니다. 자세한 배경은 위키의 [Kyverno](https://github.com/UHeeJoon/homelab/wiki/Kyverno), [Tetragon](https://github.com/UHeeJoon/homelab/wiki/Tetragon) 문서에 있습니다.

- **배포 시점 (Kyverno)**: `aiops`, `mcp`, `mlops`, `demo`의 파드는 이미지가 digest(`@sha256:`)로 고정돼 있어야 하고, kube-chatops 자체 이미지는 CI의 cosign 서명이 있어야 합니다. 둘 다 어기면 파드가 만들어지지 않습니다(`Deny`). 오퍼레이터가 끼워 넣는 사이드카·init 이미지도 대상이므로, 이 네임스페이스에 새 이미지를 들일 때는 digest부터 붙입니다.
- **실행 시점 (Tetragon)**: 클러스터 전체에 기록만 하는 정책 5개(`webshell`, `dropper`, `privesc`, `webroot-tamper`, `memory-tamper`)가 걸려 있습니다.
- **런타임 보호는 라벨로 opt-in**: 특정 네임스페이스에 박아 두지 않고, 파드 템플릿(`spec.template.metadata.labels`)에 라벨을 붙인 워크로드에만 적용합니다(`components/operators/tetragon-policies/runtime-guard.yaml`).

  | 라벨 | 동작 |
  |---|---|
  | `kube-chatops.io/runtime-guard: audit` | 기록만. 새 워크로드는 여기서 시작해 며칠 지켜봅니다 |
  | `kube-chatops.io/runtime-guard: enforce` | 내려받기·정찰·원격 접속 도구(`curl`, `wget`, `nc`, `nmap`, `ssh` 등)와 패키지 설치(`apt`, `pip`, `npm` 등) 실행을 그 프로세스만 종료. 파일 지우기, mount, 커널 모듈 올리기는 기록 |

  라벨이 붙은 파드는 이 밖에 시그널(kill) 호출도 기록합니다(`runtime-guard-signal-audit`).
  막으면 `RuntimeGuardBlocked` 알림이 Slack과 KubeScope 채널로 갑니다. 라벨이 붙은 파드의 실행 기록은 Loki로 나가고, `mlops`의 두 작업이 이를 읽습니다.
  - **정책 제안 학습**: 사람이 Slack에서 승인한 제안은 PR로 제안마다 파일 하나(`components/operators/tetragon-policies/learned-<제안 id>.yaml`)가 됩니다. 되돌릴 때는 그 파일을 지우는 PR을 올립니다.
  - **런타임 이상 판단(`runtime-judge`)**: 1분마다 파드 안 세션을 판단해 위험하면 알림을 냅니다.

## 클러스터

| 항목 | 값 |
|---|---|
| 노드 | `kube-master` 192.168.123.105 (control-plane), `kube-worker` 192.168.123.100 (둘 다 고정 IP) |
| 노드 간 통신 | 랜선 직결 (`eno1` 2.5G). 노드 IP와 API 서버는 `10.10.10.1`(master) / `10.10.10.2`(worker). WiFi 주소는 인터넷과 노트북 kubectl 용 |
| 네트워크 | Cilium (native routing, kube-proxy 대체, LB-IPAM, Gateway API) |
| LoadBalancer IP | 192.168.123.200-210 |
| 외부 진입 | `public-gateway` .201, `admin-gateway` .202 → Cloudflare Tunnel → `*.ascode.click` |
| 스토리지 | Longhorn (`longhorn-prod` 기본, 앱이 스스로 복제하면 `longhorn-single`) |
| 비밀 값 | Vault에 저장하고 External Secrets로 주입. Git에는 참조만 있음 |
| 정책 | Kyverno (이미지 서명·digest 확인), Tetragon (런타임 기록·차단), 네임스페이스별 기본 차단 NetworkPolicy |
| 네트워크 흐름 기록 | Hubble 흐름 중 정책 판정·막힘·L7 만 상대·포트·판정별 1분 집계로 Loki 에 보냅니다(KubeScope 가 격리 파드의 지난 흐름을 읽음). 설정은 ConfigMap `cilium-flowlog-config` 를 고치면 agent 재시작 없이 바뀝니다 |
| 알림 | Alertmanager 의 warning·critical 가운데 `kube_chatops="true"` 가 없는 플랫폼 알림은 chat-gateway(`aiops`)를 거쳐 Slack 에 한국어 공통 틀(제목·영향·할 일·근거)로 올라갑니다. 해소되면 새 글 대신 원래 글을 고칩니다. 규칙에 `title`·`impact`·`action`·`value`·`window` 어노테이션을 채웁니다. `kube_chatops="true"` 알림은 테넌트의 AlertmanagerConfig 가 n8n 의 AI 조사로 보냅니다 |

## 처음 설치할 때

```bash
helm repo add cilium https://helm.cilium.io
helm repo add argo https://argoproj.github.io/argo-helm

# 1. CNI
helm upgrade --install cilium cilium/cilium -n kube-system \
  --version 1.19.4 -f bootstrap/cilium-values.yaml

# 2. Argo CD
helm install argocd argo/argo-cd -n cicd --create-namespace \
  --version 9.5.16 -f bootstrap/argocd-values.yaml

# 3. root App
kubectl apply -f bootstrap/root-app.yaml

# 4. Vault unseal (Vault가 뜬 뒤)
kubectl -n security exec -it vault-0 -- vault operator unseal
```

4번 전까지는 Vault를 쓰는 App들이 실패와 재시도를 반복하는데, 정상입니다. unseal하면 알아서 맞춰집니다.
GitLab 애플리케이션 저장소의 읽기 자격도 이때 `cicd-secrets` App이 Vault(`secret/cicd/gitlab`)에서 만들어 줍니다.

### Vault unseal

평소에는 `vault-unsealer` 파드(`components/operators/vault-unsealer/`)가 sealed 상태를 보면 unseal 키를 대신 넣습니다.
이 파드가 읽는 키 Secret `security/vault-unseal-keys`는 Git에 두지 않고 사람이 직접 만듭니다. 처음 설치할 때 한 번 만들어 두면 그 뒤 재부팅에는 손이 가지 않습니다.

Secret이 없거나 파드가 동작하지 않으면 위 4번 명령으로 직접 unseal합니다. Vault가 5분 넘게 준비되지 않으면 `VaultSealedOrDown` 알림이 옵니다.

## 운영 메모

- 노드를 재부팅하면 Vault가 잠긴 채로 뜹니다. `vault-unsealer` 파드가 자동으로 풀고, 실패하면 [Vault unseal](#vault-unseal)의 수동 절차를 따릅니다.
- Cilium과 Argo CD는 Argo CD가 관리하지 않습니다. 버전을 올릴 때는 `bootstrap/`의 values로 직접 `helm upgrade` 합니다.
- 새 구성 요소를 추가할 때는 `apps/<분류>/`에 Application을, `components/<분류>/`에 내용을 넣습니다. 새 Helm 저장소를 쓰면 해당 AppProject의 `sourceRepos`에도 추가해야 동기화됩니다.
- 새 호스트(`*.ascode.click`)는 HTTPRoute만으로는 밖에서 열리지 않습니다. master PC의 Cloudflare Tunnel 설정 파일에도 호스트를 추가해야 합니다.
- `monitoring`은 나가는 통신도 기본 차단입니다. 지표 포트를 여는 구성 요소를 추가하면 `components/platform/network-policies/monitoring-netpol.yaml`의 허용 목록도 같이 고칩니다.
