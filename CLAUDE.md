# devgenie-ai-engine CLAUDE.md

## 이 레포가 하는 일

DevGenie의 **FastAPI AI Engine + Worker** 레포다. 두 가지 역할을 담당한다.

```
[역할 1] FastAPI AI Engine (:8000)
  Worker가 호출 → 자연어 프롬프트 해석 → Terraform 파라미터 생성

[역할 2] Worker (Job Executor) (:9090)
  Spring Boot가 호출 → Job 수신 → FastAPI 호출 → Terraform 실행 → Ansible 실행 → DB 상태 업데이트
```

**외부 사용자가 직접 호출하지 않는다. Private Zone 전용 내부 서비스다.**

---

## 기술 스택

- Python 3.11+
- FastAPI (AI Engine: :8000, Worker: :9090)
- LLM: 외부 LLM API 연동 (OpenAI / Anthropic 등)
- Terraform CLI 실행 (subprocess)
- Ansible CLI 실행 (subprocess)
- PostgreSQL 직접 접근 (JDBC가 아닌 psycopg2 또는 SQLAlchemy)
- 인증: Internal Token (헤더 기반)

---

## 프로젝트 구조

```
devgenie-ai-engine/
├── ai_engine/              # FastAPI AI Engine 앱
│   ├── main.py
│   ├── routers/
│   │   └── generate.py     # POST /generate — 파라미터 생성
│   ├── services/
│   │   └── llm_service.py  # LLM API 호출 로직
│   └── models/
│       └── schemas.py      # Pydantic 모델
├── worker/                 # Worker 앱
│   ├── main.py
│   ├── routers/
│   │   └── jobs.py         # POST /jobs — Job 수신
│   ├── executor/
│   │   ├── terraform.py    # terraform apply/destroy CLI 래퍼
│   │   └── ansible.py      # ansible-playbook CLI 래퍼
│   ├── client/
│   │   ├── ai_client.py    # FastAPI AI Engine 호출
│   │   └── server_client.py # Spring Boot 콜백 전송
│   └── db/
│       └── repository.py   # Job/Workspace 상태 업데이트
├── shared/                 # 공통 모듈
│   ├── config.py
│   └── logger.py
├── requirements.txt
└── docker-compose.yml
```

---

## Worker 실행 흐름 (핵심)

```
Spring Boot → POST /jobs (Worker :9090)
  │
  ├─ Job status=RUNNING, step=VALIDATING
  ├─ FastAPI AI Engine 호출 → 템플릿 기반 Terraform 파라미터 생성
  ├─ Workspace status=PROVISIONING, step=PROVISIONING
  ├─ terraform apply 실행
  │    └─ K8s Namespace / PVC / Deployment / Service / Ingress 생성
  ├─ Workspace status=CONFIGURING, step=CONFIGURING
  ├─ ansible-playbook 실행
  │    └─ code-server 설치 및 Runtime 환경 구성
  ├─ step=FINALIZING
  │    └─ 접속 URL 확정 (ws-{random}.devgenie.io)
  ├─ Workspace status=RUNNING, step=COMPLETED
  └─ Job status=SUCCESS, finishedAt 기록
     + Spring Boot /internal/jobs/callback 에 결과 POST
```

삭제 흐름:
```
Spring Boot → DELETE Job → terraform destroy → K8s Namespace 삭제
→ Workspace status=DELETED
```

---

## 상태값 (Spring Boot와 반드시 동일하게 사용)

### Job Status
`PENDING` → `RUNNING` → `SUCCESS` | `FAILED` | `CANCELED`

### Job Step
`VALIDATING` → `PROVISIONING` → `CONFIGURING` → `FINALIZING` → `COMPLETED` | `ERROR`

### Workspace Status
`REQUESTED` → `PROVISIONING` → `CONFIGURING` → `RUNNING`
`RUNNING` → `DELETING` → `DELETED`
실패 시 → `FAILED`

---

## 코딩 규칙

### 반드시 지킬 것
- Terraform/Ansible CLI는 반드시 subprocess로 실행, 직접 Python 라이브러리로 대체하지 않는다
- CLI 실행 시 로그는 Job 테이블에 저장한다 (민감 정보 제외)
- 실패 시 반드시 `errorMessage`를 DB에 저장하고 Spring Boot에 콜백을 보낸다
- 멱등성 보장: terraform apply는 반복 실행해도 같은 결과여야 한다
- 민감 정보(비밀번호, SSH 키, 토큰)는 로그에 출력하지 않는다

### 환경변수 (하드코딩 금지)
```
SPRING_BOOT_URL=http://app-vm:8080
AI_ENGINE_URL=http://localhost:8000
INTERNAL_TOKEN=...
DB_HOST / DB_PORT / DB_NAME / DB_USER / DB_PASSWORD
LLM_API_KEY=...
KUBECONFIG=~/.kube/config
```

### 네이밍
- 파일/모듈: snake_case (`terraform_executor.py`)
- 클래스: PascalCase (`TerraformExecutor`)
- 함수/변수: snake_case (`run_terraform_apply`)
- 상수: UPPER_SNAKE_CASE (`MAX_RETRY_COUNT`)

---

## 빌드 & 실행

```bash
# 의존성 설치
pip install -r requirements.txt

# AI Engine 실행 (개발)
uvicorn ai_engine.main:app --host 0.0.0.0 --port 8000 --reload

# Worker 실행 (개발)
uvicorn worker.main:app --host 0.0.0.0 --port 9090 --reload

# Docker
docker-compose up --build
```

---

## 연관 레포

- `devgenie-server` — Worker에게 Job을 보내는 Spring Boot (:8080)
- `devgenie-terraform` — Worker가 실행하는 Terraform HCL 코드
- `devgenie-infra` — Worker가 실행하는 Ansible 플레이북, K8s 매니페스트
