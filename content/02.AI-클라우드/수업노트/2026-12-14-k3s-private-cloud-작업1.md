---
title: "2026-12-14 로컬 프라이빗 클라우드 작업1 — VM 3대, K3s Server/Agent, 사설 레지스트리, Helm 배포·롤백, NetworkPolicy"
date: 2026-12-14
tags:
  - 수업노트
  - kubernetes
  - k3s
  - helm
  - docker
  - registry
  - networkpolicy
  - multipass
---

> [!abstract] 오늘의 이야기
> 지난주에는 AWS가 다 해 줬다. 클러스터는 **EKS**가, 이미지 창고는 **ECR**이, 손님이 들어오는 문은 **ALB**가 맡았다. 이번엔 조건이 바뀌었다. "**클라우드 비용 없이, 인터넷 밖으로 이미지를 내보내지 않고**, 우리 서버만으로 똑같이 돌려 보자." 그래서 내 PC 안에 VM 3대를 만들고, AWS가 대신 해 주던 일을 하나씩 **직접** 세웠다.

## 한눈에 보기

| 단계 | 쉬운 비유 | 실제로 한 일 |
| --- | --- | --- |
| 01 VM 준비 | 공장 부지에 건물 3동 짓기 | Multipass로 Ubuntu VM 3대 생성 |
| 02 설치 | 본사·현장 세우고 현장을 본사에 등록 | K3s Server 설치, Agent를 토큰으로 가입, Helm·Docker 설치 |
| 03 레지스트리 | 사내 창고 만들기 | Distribution Registry 실행, 공장 이미지 Build/Push/Pull |
| 04 Helm 배포 | 설계도 한 장으로 라인 3개 가동 | `range`로 line1~3 + reporter 배포 |
| 05 업그레이드·롤백 | 새 기계로 교체했다가 원래대로 되돌리기 | 1.0 → 1.1 → 1.0 |
| 06 NetworkPolicy | 출입 명부 만들기 | 각 라인은 자기 센서의 보고만 받게 제한 |

## 완성된 구조

```
[내 PC (Windows, Hyper-V)]
 ├─ dev-control-01  = 본사      (K3s Server, Helm)          172.18.188.222
 ├─ dev-worker-01   = 공장 현장 (K3s Agent)                 172.18.184.52
 └─ dev-registry-01 = 사내 창고 (Docker + Registry :5000)   172.18.179.219

factory 네임스페이스 (Helm 릴리스 "factory")
 ├─ line1 ◀── line1-reporter   (1초마다 "1개 생산" 보고)
 ├─ line2 ◀── line2-reporter
 └─ line3 ◀── line3-reporter
   ※ NetworkPolicy: 각 라인은 자기 reporter 의 보고만 받음
```

| AWS (지난주) | 로컬 (오늘) | 바뀐 점 |
| --- | --- | --- |
| EKS | VM + K3s | 클러스터를 내가 설치·운영 |
| ECR | Registry 전용 VM | 이미지 창고도 내가 운영 |
| ALB | Traefik (K3s 기본) | Ingress는 그대로 쓸 수 있음 |
| YAML + kubectl apply | Helm 차트 | 반복·버전·롤백을 Helm이 관리 |
| 모든 Pod가 서로 통신 | NetworkPolicy | 허용한 통신만 통과 |

## 용어 정리

| 용어 | 한 문장 설명 |
| --- | --- |
| VM | PC 안에 만든 가상의 컴퓨터. 한 대의 PC를 여러 대처럼 쓴다. |
| Multipass | Ubuntu VM을 명령 한 줄로 만들고 지우는 도구 (Windows에선 Hyper-V를 사용). |
| K3s | 가벼운 쿠버네티스. 설치가 한 줄이고 Traefik·local-path 등이 기본으로 들어 있다. |
| Server (컨트롤 플레인) | 클러스터의 **본사**. "어느 Pod를 어디에 띄울지" 결정하고 API를 제공한다. |
| Agent (워커 노드) | 클러스터의 **현장**. 본사 지시를 받아 Pod를 실제로 실행한다. AI 에이전트와는 다른 뜻. |
| 노드 토큰 | 현장이 본사에 가입할 때 내미는 **사원증**. |
| 레지스트리 | 컨테이너 이미지를 보관하는 **창고**. ECR·Docker Hub가 대표적. |
| 이미지 / 태그 | 프로그램을 실행 가능한 상태로 포장한 것 / 그 포장의 버전 이름 (`factory:1.0`). |
| Push / Pull | 창고에 이미지 넣기 / 창고에서 이미지 꺼내기. |
| Helm 차트 | 쿠버네티스 YAML의 **설계도(템플릿) + 주문서(values)**. |
| 릴리스 / 리비전 | Helm으로 설치한 묶음 / 그 묶음의 변경 이력 번호. |
| NetworkPolicy | Pod에 들어오는 통신을 제한하는 **출입 명부**. |

---

## 01. VM 준비 — 건물 3동 짓기

**왜 하나?**
역할을 섞지 않기 위해서다. 본사(관리), 현장(실행), 창고(이미지 보관)를 나눠 두면 하나가 문제가 생겨도 다른 곳에 영향이 적고, 일이 많아지면 **현장 VM만 늘리면** 된다.

**먼저 자원부터 확인했다.** 강사님이 특히 강조한 습관이다. "이 프로그램 설치하려면 CPU·메모리가 얼마 필요하지?"를 먼저 따져야 비용과 성능을 예측할 수 있다.

- 내 PC: CPU 8개, RAM 31.7GB, D 드라이브 여유 약 300GB
- 배분: 본사 2C/4G, 현장 2C/4G, 창고 1C/2G → 총 CPU 5, RAM 10G (나머지는 Windows 몫)

```powershell
multipass launch 24.04 --name dev-control-01  --cpus 2 --memory 4G --disk 20G
multipass launch 24.04 --name dev-worker-01   --cpus 2 --memory 4G --disk 20G
multipass launch 24.04 --name dev-registry-01 --cpus 1 --memory 2G --disk 20G
multipass list
```

> [!warning] 겪은 문제: 0x80070070 (디스크 공간 부족)
> 본사 VM은 만들어졌는데 나머지 2대가 실패했다. Hyper-V는 VM을 켤 때 **메모리 크기만큼의 파일(.VMRS)** 을 디스크에 미리 잡는데, 그 기본 위치가 **C 드라이브**였고 C가 꽉 차 있었다.
> 해결: 관리자 PowerShell에서 Hyper-V 기본 경로를 D로 옮기고 다시 생성.
> ```powershell
> Set-VMHost -VirtualMachinePath "D:\Hyper-V\Virtual Machines"
> ```
> 교훈: "디스크 여유"는 VM 디스크뿐 아니라 **메모리 파일이 어디에 생기는지**까지 봐야 한다.

> [!tip] 01 핵심
> 설치보다 **자원 산정**이 먼저. 역할별로 서버를 나누면 확장(현장 추가)과 장애 격리가 쉬워진다.

---

## 02. K3s·Helm·Docker 설치 — 본사 세우고 현장 등록하기

### ① 본사(Server) 세우기
```bash
curl -sfL https://get.k3s.io | sh -s - --write-kubeconfig-mode 644
```
- 아무 옵션 없이 설치하면 **Server**가 된다.
- `--write-kubeconfig-mode 644`: 설정 파일을 누구나 읽게 해서 `sudo` 없이 `kubectl`을 쓰게 한다.
- 설치 직후 `kubectl get nodes`가 `No resources found`였는데, 본사가 자기를 등록하는 데 몇십 초 걸려서다. 잠시 뒤 `Ready`.

### ② 현장(Agent)을 본사에 가입시키기
현장은 혼자 일하지 않는다. **본사 주소 + 사원증(토큰)** 을 들고 가입한다.
```bash
# 본사에서 사원증 확인
sudo cat /var/lib/rancher/k3s/server/node-token

# 현장에서: 이 두 값을 주고 설치하면 Server가 아니라 Agent로 설치됨
curl -sfL https://get.k3s.io | K3S_URL=https://<본사IP>:6443 K3S_TOKEN=<토큰> sh -
```
- `6443`: 쿠버네티스 API 서버 포트 (본사의 접수 창구).
- 결과: `dev-control-01 (control-plane)`, `dev-worker-01 (<none>)` 둘 다 Ready.
- 현장의 ROLES가 `<none>`인 건 정상. 관리 역할이 없다는 뜻이다.

> [!note] 여기서 "에이전트"는?
> AI 에이전트가 아니라 **서버의 지시를 받아 실행하는 프로그램**이다. 예전에 설치했던 Wazuh 에이전트와 같은 의미.

### ③ Helm은 본사에만
```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml   # Helm은 K3s 설정 파일을 스스로 못 찾음
helm list -A                                   # traefik 이 보이면 연결 성공
```
Helm은 "본사에서 내리는 주문서"라서 본사에만 있으면 된다.

### ④ Docker는 창고에만
```bash
sudo apt-get install -y docker.io
sudo usermod -aG docker ubuntu
sudo docker run --rm hello-world
```
본사·현장은 K3s 안에 든 **containerd**로 컨테이너를 돌리므로 Docker가 필요 없다. 이미지를 **만들고(Build) 올리는(Push)** 일만 창고 VM이 맡는다. 강사님이 "Docker는 일부러 여기에만 깔았다"고 한 이유.

> [!tip] 02 핵심
> Server = 결정, Agent = 실행. Agent는 **URL + 토큰**으로 가입한다. 도구는 필요한 곳에만 설치한다.

---

## 03. 사설 레지스트리 — 사내 창고 만들기

**왜 Docker Hub를 안 쓰나?**
- 무료로 올리면 **누구나 볼 수 있다**(비공개는 유료).
- 은행·공공기관처럼 **망분리**된 곳은 내부망에서 인터넷이 아예 안 된다. 외부 창고를 못 쓰니 **내부 창고**가 필수다.

### ① 창고 열기
```bash
sudo docker run -d --name registry --restart=always \
  -p 5000:5000 -v /var/lib/registry:/var/lib/registry registry:2
curl http://localhost:5000/v2/_catalog      # {"repositories":[]}
```
- `--restart=always`: VM이나 Docker가 재시작돼도 자동으로 다시 켜짐.
- `-v`: 이미지 데이터를 VM 디스크에 보관 → 컨테이너를 지워도 이미지는 남음.
- 본사·현장에서도 같은 주소로 조회해서 **VM 간 통신**을 미리 확인했다.

### ② "이 창고는 믿어도 된다" 등록하기
이 창고는 **HTTPS가 아닌 HTTP**다. Docker와 K3s는 기본적으로 HTTP 창고를 거부하므로 따로 등록해야 한다. 안 하면 Pod가 `ImagePullBackOff`로 이미지를 못 받는다.

| 어디에 | 파일 | 용도 |
| --- | --- | --- |
| 본사·현장 (K3s) | `/etc/rancher/k3s/registries.yaml` | 이미지 **꺼내기(Pull)** |
| 창고 (Docker) | `/etc/docker/daemon.json` | 이미지 **넣기(Push)** |

```yaml
# registries.yaml
mirrors:
  "172.18.179.219:5000":
    endpoint:
      - "http://172.18.179.219:5000"
```
```json
{ "insecure-registries": ["172.18.179.219:5000"] }
```

### ③ 공장 이미지 Build → Push → Pull
```bash
docker build -t 172.18.179.219:5000/factory:1.0 .
docker push 172.18.179.219:5000/factory:1.0
curl http://localhost:5000/v2/factory/tags/list     # {"name":"factory","tags":["1.0"]}
```
현장 노드에 이 이미지로 Pod를 띄워서 **K3s가 창고에서 꺼내 오는 것(Pull)** 까지 확인했다.

> [!info] 공장 프로그램 (지난주 원본 대신 교안 특징대로 새로 작성)
> - `LINE_NAME`만 바꿔 line1~3으로 실행 (같은 이미지)
> - `POST /api/report` 로 생산 보고를 받음 — **보낸 사람을 확인하지 않음**
> - 생산량은 **메모리에만** 저장 → Pod가 죽으면 0
> - 1초마다 온도 55~75도 변화, 3초간 보고 없으면 `STOPPED`
> - 같은 이미지를 `MODE=reporter`로 실행하면 1초마다 보고하는 센서 역할

> [!tip] 03 핵심
> 사설 레지스트리 = 내 망 안의 이미지 창고. HTTP 창고는 **Pull 쪽(K3s)과 Push 쪽(Docker) 둘 다** 신뢰 등록이 필요하다. 실무에선 HTTPS·인증·취약점 검사가 붙은 **Harbor**를 많이 쓴다.

---

## 04. Helm 차트 배포 — 설계도 한 장으로 라인 3개

**왜 Helm?**
line1~3은 이름만 다르고 내용이 같다. YAML을 세 번 복사하면 하나 고칠 때 세 군데를 다 고쳐야 한다. Helm은 **설계도(템플릿)는 하나, 다른 부분은 주문서(values)** 로 뺀다.

```yaml
# values.yaml (주문서)
image:
  repository: 172.18.179.219:5000/factory
  tag: "1.0"
lines: [line1, line2, line3]
```
```yaml
# templates/lines.yaml (설계도) — 라인 목록을 돌면서 반복 생성
{{- range $line := .Values.lines }}
kind: Deployment   # 라인 Pod
metadata:
  name: {{ $line }}
...
kind: Service      # "line1" 이라는 이름으로 접속하는 주소
...
kind: Deployment   # {{ $line }}-reporter (센서)
{{- end }}
```

```bash
helm lint ./factory-chart                       # 문법 검사
helm template factory ./factory-chart           # 실제 만들어질 YAML 미리보기
helm upgrade --install factory ./factory-chart \
  -n factory --create-namespace --set image.repository=<창고주소>/factory --wait
```
- 결과: Service 3개 + Deployment 6개, Pod 6개 Running, line1~3 모두 `RUNNING`.
- Pod는 대부분 **현장 노드**에 배치됐다. 본사에는 시스템 Pod(coredns, traefik 등)가 이미 있어서 스케줄러가 여유 있는 쪽을 골랐다.
- 라인 추가는 `lines`에 `line4`를 한 줄 넣으면 끝.

> [!tip] 04 핵심
> **같은 것 반복 → `range`**, **바뀌는 값 → values**. 배포 전 `lint`와 `template`으로 미리 확인하는 습관.

---

## 05. Upgrade & Rollback — 새 기계로 바꿨다가 되돌리기

**왜?** 배포는 한 번으로 끝나지 않는다. 새 버전을 올렸다가 문제가 생기면 **빨리 되돌리는 것**이 운영의 기본이다.

```bash
# 1.1 이미지 만들기 (응답에 version 필드 추가)
docker build --build-arg APP_VERSION=1.1 -t <창고>/factory:1.1 . && docker push <창고>/factory:1.1

# 업그레이드: 기존 설정은 유지(--reuse-values)하고 태그만 변경
helm upgrade factory ./factory-chart -n factory --reuse-values --set image.tag=1.1 --wait

# 이력 보기 / 되돌리기
helm history factory -n factory
helm rollback factory 1 -n factory --wait
```

관찰한 것:
1. **롤링 업데이트** — 새 Pod가 준비된 뒤 옛 Pod가 내려간다 (`Running`과 `Terminating`이 잠깐 공존). 서비스가 끊기지 않는다.
2. **생산량 리셋** — 업그레이드 전 139였던 생산량이 새 Pod에서 4부터 다시 셌다. 데이터가 Pod 메모리에만 있기 때문 → 그래서 다음 작업에서 **DB + PVC**가 필요하다.
3. **롤백도 새 리비전** — 과거로 "되감기"가 아니라 1번 내용으로 **새 리비전을 하나 더** 만든다 (`Rollback to 1`).
4. `APP VERSION` 열은 `Chart.yaml`의 값이라 이미지 태그를 바꿔도 그대로다. 실무에선 같이 올려 준다.

> [!tip] 05 핵심
> Upgrade → 확인 → 문제 시 Rollback. 모든 변경은 `helm history`에 남는다. Pod 교체 = 메모리 데이터 소실.

---

## 06. NetworkPolicy — 출입 명부 만들기

**문제:** 쿠버네티스는 기본적으로 **모든 Pod가 서로 통신할 수 있다**. 공장의 `/api/report`는 보낸 사람을 확인하지 않으니, 아무 Pod나 "1000개 만들었어요"라고 거짓 보고를 할 수 있다.

**직접 공격해 봤다.**
```text
[정책 전] 공격자 Pod → line1 : {"accepted": 1000}   생산량 431 → 1431 (가짜 1000개 반영)
```

**출입 명부** — 라인마다 "자기 센서만 들어올 수 있음"
```yaml
{{- range $line := .Values.lines }}
kind: NetworkPolicy
metadata:
  name: {{ $line }}-allow-own-reporter
spec:
  podSelector:            # 이 정책이 지키는 대상
    matchLabels: { role: line, line: {{ $line }} }
  policyTypes: [Ingress]  # 들어오는 통신을 제한
  ingress:
    - from:
        - podSelector:    # 들어올 수 있는 쪽
            matchLabels: { role: reporter, line: {{ $line }} }
      ports:
        - { protocol: TCP, port: 8080 }
{{- end }}
```
```bash
helm upgrade factory ./factory-chart -n factory --reuse-values --set networkPolicy.enabled=true
```

**결과**

| 보내는 쪽 → 받는 쪽 | 결과 |
| --- | --- |
| 공격자 Pod → line1 | ❌ `Connection refused` |
| line2-reporter → line1 | ❌ 차단 (같은 공장이라도 다른 라인 센서는 불가) |
| line1-reporter → line1 (정상) | ✅ 계속 `RUNNING` |

> [!note] 왜 timeout이 아니라 refused?
> K3s의 NetworkPolicy 처리기(kube-router)는 막힌 요청을 조용히 버리지 않고 **즉시 거절**한다. 어느 쪽이든 차단된 것은 같다.

> [!tip] 06 핵심
> 기본은 "전부 허용" → NetworkPolicy로 **필요한 통신만 허용**(최소 권한). 인증 없는 API의 약점을 네트워크 단에서 보완했다. 정책 대상은 **라벨**로 고른다.

---

## 실습 중 겪은 문제

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| VM 생성 실패 `0x80070070` | Hyper-V 메모리 파일(.VMRS)이 꽉 찬 C에 생성됨 | `Set-VMHost -VirtualMachinePath D:\...` |
| K3s 설치 직후 `No resources found` | 노드 등록까지 몇십 초 걸림 | 잠시 후 재조회 → Ready |
| 배포 직후 생산량이 2~3뿐 | 라인이 준비되기 전 센서가 먼저 떠서 초기 보고 실패 | 시간이 지나 정상 증가(139) 확인 |
| 지난주 공장 원본 소스 없음 | EKS 실습 정리 때 삭제 | 교안 특징대로 새로 작성 |

## 다시 시작할 때 체크

1. `multipass list` — VM 3대 Running, **IP가 바뀌었는지** (PC 재부팅 시 바뀔 수 있음)
2. IP가 바뀌었다면 `registries.yaml`, `daemon.json`, Helm `image.repository` 다시 맞추기
3. `kubectl get nodes` → 2대 Ready / `kubectl get pods -n factory`
4. 스크립트·소스·차트 위치: `D:\lab\k3s-lab` (01~13 스크립트, `factory/`, `factory-chart/`)

## 단계별 한 줄 요약

- **01** 설치 전에 자원부터 계산하고, 역할별로 VM을 나눈다.
- **02** Server는 결정, Agent는 실행. Agent는 URL + 토큰으로 가입한다.
- **03** 사설 레지스트리 = 내 망 안의 이미지 창고. HTTP면 Push·Pull 양쪽에 신뢰 등록.
- **04** 반복은 `range`, 바뀌는 값은 values. 라인 추가는 한 줄.
- **05** Upgrade → 문제 시 Rollback. 롤백도 새 리비전. Pod 교체 = 메모리 데이터 소실.
- **06** 기본은 전부 허용. NetworkPolicy로 필요한 통신만 남긴다.

## 면접용 30초 답변

> AWS EKS·ECR로 운영하던 서비스를 Multipass VM 3대로 옮겨 프라이빗 클라우드를 직접 구성했습니다. K3s Server를 세우고 워커를 토큰으로 가입시켰으며, 망분리 환경을 가정해 사설 레지스트리에 이미지를 Build/Push했습니다. Helm `range`로 생산 라인 3개를 하나의 차트로 배포하고 1.1 업그레이드와 롤백을 검증했습니다. 마지막으로 인증 없는 보고 API에 가짜 데이터 1000건이 주입되는 것을 확인한 뒤, NetworkPolicy로 라인별 센서만 허용해 차단했습니다. 진행 중 Hyper-V가 C 드라이브에 메모리 파일을 만들어 VM 생성이 실패한 문제를 저장 경로를 옮겨 해결했습니다.

## 다음 (작업2)

- 07 데이터 파이프라인과 품질 — 메모리에만 있던 생산량을 PostgreSQL + PVC로 보존
- 08 Prometheus & Grafana — "3초 무응답 = 라인 정지"를 지표·알림으로
- 09 노드별 Pod 배치와 자원 관리
- 10 Argo CD GitOps

## 관련 노트

- [[2026-12-02-k8s-on-ec2-ep1-ep9]] — EC2 한 대에 k3s 올린 실습 (오늘은 VM 3대로 Server/Agent 분리)
