# AXIS - AI Peer Intelligence Monitor

AI를 활용한 Peer사 동향 모니터링 서비스

## 1. 프로젝트 소개

AXIS는 국내 주요 Peer사의 뉴스, 공시, IR, 채용, 시장 신호를 자동 수집하고 AI가 전략적 의미를 정리해 주는 전략기획 지원 서비스입니다. 전략기획 담당자가 매일 반복적으로 수행하던 데스크 리서치 업무를 자동화하고, 중요한 변화 신호를 카드뉴스와 브리핑 형태로 빠르게 전달하는 것을 목표로 합니다.

핵심 목적은 두 가지입니다.

1. Peer사의 의미 있는 움직임을 빠짐없이 빠르게 모니터링한다.
2. 공개 정보 기반으로 SK AX 관점의 시사점 초안을 제공해 전략기획자의 판단 시간을 줄인다.

AXIS에서 AI는 전략 자체를 대신 결정하는 도구가 아니라, 반복적인 탐색, 필터링, 요약, 근거 정리, 초기 시사점 도출을 맡는 업무 증강 도구입니다. 최종 판단은 사람이 수행하며, AI 결과물은 출처와 검증 정보를 함께 제공하는 방식으로 설계되었습니다.

## 2. 문제 정의

사업전략 조직은 전략 수립 전에 시장, 경쟁사, 기술, 정책, 고객 산업의 변화를 지속적으로 조사해야 합니다. 하지만 뉴스와 공시, 리포트, 채용공고, 공식 발표는 매일 대량으로 발생하고, 사람이 모든 자료를 읽고 의미 있는 항목만 선별하기에는 시간이 많이 듭니다.

AXIS는 이 문제를 다음 관점에서 해결합니다.

| 관점        | 기존 방식의 어려움               | AXIS의 접근                                    |
| ----------- | -------------------------------- | ---------------------------------------------- |
| 정보 수집   | 여러 채널을 사람이 직접 확인     | 크롤러와 스케줄러가 공개 소스 상시 수집        |
| 정보 선별   | 단순 키워드 검색은 노이즈가 많음 | 기업, 섹터, 이벤트, 전략 관련도를 함께 판단    |
| 근거 확인   | 요약만 보면 출처 추적이 어려움   | 원문 링크, 파싱 근거, Evidence Payload 저장    |
| 시사점 도출 | 매번 새로 문맥을 구성해야 함     | Peer 프로필, SK AX 관점, 산업 맥락을 함께 반영 |
| 전달        | 리서치 결과를 별도 문서로 재가공 | 카드뉴스, 브리핑, 검색, 대시보드로 제공        |

## 3. 고객과 사용 시나리오

주 사용자는 전략기획, 사업개발, 경영기획, 신사업 검토를 담당하는 실무자와 리더입니다. 이들이 필요로 하는 "의미 있는 뉴스"는 단순 언급량이 많은 뉴스가 아니라, 전략적 행동으로 해석될 수 있는 신호입니다.

의미 있는 신호의 예시는 다음과 같습니다.

| 신호 유형      | 예시                                                     |
| -------------- | -------------------------------------------------------- |
| 사업 확장      | AI, 클라우드, 데이터센터, 스마트팩토리 등 성장 영역 투자 |
| 고객/산업 변화 | 대형 수주, 산업별 DX 프로젝트, 공공/금융/제조 신규 진입  |
| 기술 방향      | 생성형 AI, Agentic AI, RAG, 보안, 데이터 플랫폼 고도화   |
| 재무/성과      | 매출, 영업이익, 수익성, 특정 사업부 성장률               |
| 조직/채용      | 특정 기술 직무 채용 증가, 신규 조직 신설, 역량 내재화    |
| 리스크         | 규제, 보안 사고, 사업 철수, 경쟁사 가격/파트너 전략 변화 |

## 4. 주요 기능

| 기능            | 설명                                                                                      |
| --------------- | ----------------------------------------------------------------------------------------- |
| Peer사 모니터링 | 삼성SDS, LG CNS, 현대오토에버, 포스코DX 등 주요 Peer사의 공개 정보를 수집하고 비교합니다. |
| 카드뉴스 생성   | 수집된 원문을 분석해 핵심 이슈, 변화 신호, SK AX 관점의 시사점을 카드 형태로 제공합니다.  |
| Evidence Chain  | AI가 생성한 카드에 원문 링크, 출처, 재무 참조, 검증 메타데이터를 함께 보관합니다.         |
| 브리핑          | 매일 또는 사용자가 요청한 시점에 주요 동향을 브리핑 형태로 묶어 전달합니다.               |
| 검색/RAG        | PostgreSQL과 Qdrant 기반으로 축적된 원문과 카드뉴스를 검색하고 답변 생성을 지원합니다.    |
| Peer+           | 회사별 재무, 키워드, 수주, 채용 기반 신호를 한 화면에서 비교합니다.                       |
| 믹서/인사이트   | 여러 카드를 묶어 공통 패턴과 전략 시사점을 재분석합니다.                                  |
| 키워드 그래프   | 기업, 기술, 산업 키워드 간 연결 관계를 시각화합니다.                                      |
| 관리자/운영     | 사용자, 소스, 스케줄러, 사용량, 감사 로그 등 운영 기능을 제공합니다.                      |

## 5. 전체 아키텍처

향후 세부적으로 추가예정

| 영역     | 경로               | 역할                                                               |
| -------- | ------------------ | ------------------------------------------------------------------ |
| AI 서버  | `axis-ai/`       | 수집, 파싱, 전처리, LangGraph 분석, 카드 생성, RAG 검색            |
| Backend  | `axis-backend/`  | REST API, 인증, 사용자 설정, 카드/브리핑/관리자 API, AI 서버 연계  |
| Frontend | `axis-frontend/` | 전략기획자가 사용하는 React 기반 대시보드                          |
| Infra    | `axis-infra/`    | Docker Compose, Kubernetes, OpenAPI, DB/운영 문서, 배포 매니페스트 |


## 6. AI 파이프라인

AXIS의 AI 처리는 단순 요약이 아니라 수집부터 검증 가능한 카드뉴스 생성까지 이어지는 파이프라인입니다.

```text
수집 대상 선정
  -> 크롤링 / API 수집
  -> 본문 추출 / 문서 파싱
  -> 원문 저장
  -> 관련성 평가
  -> 중복 제거 / 클러스터링
  -> 기업, 섹터, 이벤트 분류
  -> 이슈 통합
  -> Peer 전략 분석
  -> SK AX 관점 시사점 도출
  -> 카드뉴스 생성
  -> Evidence Payload 저장
  -> 브리핑 / 검색 / 대시보드 제공
```

주요 AI 컴포넌트는 다음과 같습니다.

| 컴포넌트                           | 역할                                                          |
| ---------------------------------- | ------------------------------------------------------------- |
| Crawler / Parser                   | 뉴스, 공시, IR, PDF, 채용 등 다양한 공개 소스를 구조화합니다. |
| Relevance / Dedup / Classification | 노이즈를 줄이고 분석 대상 이슈를 선별합니다.                  |
| IssueIntegrationAgent              | 여러 원문과 문서를 하나의 분석 가능한 이슈로 통합합니다.      |
| ProfileAgent                       | Peer사와 SK AX 관점의 맥락 정보를 구성합니다.                 |
| AnalysisAgent                      | Peer사의 전략적 움직임과 시장 신호를 분석합니다.              |
| ImplicationAgent                   | SK AX 관점에서 기회, 리스크, 대응 아이디어를 도출합니다.      |
| CardNewsAgent                      | 분석 결과를 사용자에게 전달 가능한 카드뉴스로 변환합니다.     |
| Evaluator / Link Verification      | 결과 품질과 근거 링크를 점검합니다.                           |
| Hybrid Search / Reranker           | 저장된 기사와 카드뉴스를 RAG 검색에 활용합니다.               |

## 7. 기술 스택

| 레이어        | 기술                                                                              |
| ------------- | --------------------------------------------------------------------------------- |
| Frontend      | React 18, TypeScript, Vite, Tailwind CSS, Radix UI, shadcn/ui 계열 컴포넌트       |
| Backend       | Java 17, Spring Boot 3.3, Spring Data JPA, Spring Security, WebClient, Flyway     |
| AI Server     | Python 3.11, FastAPI, LangGraph, LangChain, OpenAI API, FlagEmbedding, Playwright |
| Database      | PostgreSQL, Flyway migration                                                      |
| Vector Search | Qdrant                                                                            |
| API Contract  | OpenAPI YAML, SpringDoc                                                           |
| Container     | Docker, Docker Compose                                                            |
| Orchestration | Kubernetes, Kustomize, CronJob, HPA, NetworkPolicy, Ingress                       |
| Delivery      | Email briefing via backend delivery service                                       |
| Quality       | JUnit, MockMvc, pytest, Ruff, mypy, TypeScript type-check                         |

## 8. 데이터 모델 요약

AXIS의 핵심 데이터는 원문, 분석 산출물, 사용자 전달 산출물로 나뉩니다.

| 데이터                          | 설명                                                     |
| ------------------------------- | -------------------------------------------------------- |
| `raw_articles`                | 수집 원문, URL, 발행일, 본문, 출처, 관련 회사, 처리 상태 |
| `raw_article_source_metadata` | 출처별 세부 메타데이터                                   |
| `raw_article_parse_results`   | PDF, IR, DART 등 문서 파싱 결과                          |
| `peer_companies`              | Peer사 기준 정보와 Peer+ 화면용 read model               |
| `card_news`                   | 카드뉴스 본문, 키워드, 근거 기사, Evidence Payload       |
| `briefing_reports`            | 브리핑 문서와 발송 이력                                  |
| `mixer_results`               | 여러 카드의 공통 패턴 분석 결과                          |
| `insight_reports`             | 전략 인사이트 생성 결과                                  |
| `global_industry_trends`      | 글로벌 기술/산업 트렌드 분석 결과                        |
| `market_price_ohlcv`          | Peer사 주가 시계열 read model                            |

DB 변경은 `axis-backend/src/main/resources/db/migration/`의 Flyway migration으로 관리합니다.

## 9. API 구조

외부 클라이언트는 Spring Boot backend를 통해 접근하고, Python AI 서버는 내부 API로 호출되는 구조입니다.

대표 API 영역은 다음과 같습니다.

| 영역          | 대표 경로                                                                       |
| ------------- | ------------------------------------------------------------------------------- |
| Health        | `GET /health`                                                                 |
| Auth          | `/api/auth/*`                                                                 |
| Cards         | `/api/cards`, `/api/cards/today`, `/api/cards/{id}`                       |
| Monitoring    | `/api/monitoring/*`                                                           |
| Briefings     | `/api/briefings/*`                                                            |
| Search        | `/api/search`, `/api/search/suggestions`                                    |
| Mixer         | `/api/mixer/*`                                                                |
| Insights      | `/api/insights/*`                                                             |
| Notifications | `/api/notifications/*`                                                        |
| Settings      | `/api/settings/*`                                                             |
| Admin         | `/api/admin/*`                                                                |
| Pipeline Ops  | `/api/pipeline/status`, `/api/pipeline/trigger`, `/api/pipeline/delivery` |

AI 내부 API는 backend에서만 호출하는 것을 원칙으로 합니다.

| AI 내부 API                 | 역할                         |
| --------------------------- | ---------------------------- |
| `GET /health`             | AI 서버, DB, Qdrant 헬스체크 |
| `POST /pipeline/run`      | 수집/전처리 파이프라인 실행  |
| `POST /pipeline/delivery` | 브리핑 본문 생성             |
| `GET /api/cards`          | 카드뉴스 목록 조회           |
| `GET /api/cards/today`    | 당일 카드뉴스 조회           |
| `POST /search`            | 하이브리드 검색              |
| `POST /gen-search`        | 생성형 검색                  |
| `POST /insight/generate`  | 인사이트 분석                |
| `POST /mixer/analyze`     | 믹서 분석                    |
| `POST /link/verify`       | 카드 근거 링크 검증          |
| `POST /weak-signal/run`   | 약한 신호 탐지               |

## 10. 화면 구성

Frontend는 전략기획 업무 흐름에 맞춘 대시보드형 UX로 구성되어 있습니다.

| 화면          | 목적                                                |
| ------------- | --------------------------------------------------- |
| 홈            | 오늘의 주요 신호와 카드뉴스 요약                    |
| 브리핑        | 일/주간 브리핑 조회 및 생성                         |
| Peer+         | Peer사별 재무/키워드/사업 신호 비교                 |
| 카드뉴스      | AI가 생성한 동향 카드 목록과 상세                   |
| 믹서          | 여러 카드를 묶어 공통 패턴과 시사점 도출            |
| 키워드 그래프 | 기업, 기술, 산업 키워드 연결 시각화                 |
| 검색          | 축적된 원문과 카드뉴스 기반 검색                    |
| Raw Articles  | 수집 원문과 처리 상태 확인                          |
| 알림/설정     | 사용자 알림, 프로필, 접근 로그 관리                 |
| 관리자        | 사용자, Peer, 소스, 프롬프트, 스케줄러, 사용량 관리 |

## 11. 로컬 실행

전체 스택을 빠르게 확인할 때는 `axis-infra`의 Docker Compose 구성을 사용합니다.

```bash
cd axis-infra
cp .env.local.example .env.local
# .env.local에는 실제 비밀값을 커밋하지 않습니다.
docker compose --profile local --env-file .env.local up -d
```

서비스별 단독 개발 명령은 다음과 같습니다.

```bash
# AI server
cd axis-ai
uv sync
uv run uvicorn src.api.main:app --reload --port 8001

# Backend
cd axis-backend
./gradlew bootRun --args='--spring.profiles.active=local'

# Frontend
cd axis-frontend
npm install
npm run dev
```

기본 개발 포트는 다음과 같습니다.

| 서비스     |           포트 |
| ---------- | -------------: |
| Frontend   | 3000 또는 3100 |
| Backend    |           8080 |
| AI Server  |           8001 |
| PostgreSQL |           5432 |
| Qdrant     |           6333 |

## 12. Kubernetes 실행 입력 예시

이 섹션은 공개용 실행 템플릿입니다. 실제 클러스터명, namespace, registry, image tag, secret 값, 도메인은 각 환경에 맞게 치환해야 합니다.

프로젝트에는 Kustomize 기반 Kubernetes 매니페스트가 포함되어 있습니다.

```text
axis-infra/k8s/base              # 공통 리소스
axis-infra/k8s/overlays/local    # kind/minikube/docker-desktop 검증용
axis-infra/k8s/overlays/skala    # 프로젝트 운영 overlay
```

현재 저장소의 일부 매니페스트에는 프로젝트 실습/운영 환경에 맞춘 namespace와 overlay 명칭이 포함되어 있을 수 있습니다. 외부 공개 환경이나 별도 클러스터에 배포할 때는 `kustomization.yaml`, `metadata.namespace`, Ingress host, image registry를 별도 overlay에서 치환한 뒤 적용합니다.

공개 또는 외부 환경에 배포할 때는 다음 값을 반드시 환경별 overlay에서 치환합니다.

| 항목                    | 예시 placeholder                                                   |
| ----------------------- | ------------------------------------------------------------------ |
| Namespace               | `<NAMESPACE>`                                                    |
| Registry                | `<REGISTRY>/<PROJECT>`                                           |
| Image tag               | `<IMAGE_TAG>`                                                    |
| App base URL            | `<APP_BASE_URL>`                                                 |
| DB URL                  | `<POSTGRES_DSN>`                                                 |
| Qdrant URL              | `<QDRANT_URL>`                                                   |
| API keys                | `<OPENAI_API_KEY>`, `<NAVER_CLIENT_ID>`, `<DART_API_KEY>` 등 |
| Cron token / JWT secret | `<CRON_INTERNAL_TOKEN>`, `<JWT_SECRET>`                        |

### 12.1 로컬 Kubernetes 실행

kind 기준 예시입니다.

```bash
cd axis-infra

# 1. 로컬 클러스터 생성
kind create cluster --name axis-local --config k8s/overlays/local/kind-config.yaml

# 2. 로컬 이미지 빌드
docker build -t axis-frontend:dev ../axis-frontend
docker build -t axis-backend:dev ../axis-backend
docker build -t axis-ai:dev ../axis-ai

# 3. kind 클러스터에 이미지 로드
kind load docker-image axis-frontend:dev axis-backend:dev axis-ai:dev --name axis-local

# 4. Secret 생성
cp .env.local.example .env.local
# .env.local에 실제 값 입력 후:
make secret

# 5. 매니페스트 적용
kubectl apply -k k8s/overlays/local

# 6. 상태 확인
kubectl -n <NAMESPACE> get pods -w
kubectl -n <NAMESPACE> get svc,pvc,cronjob
```

로컬 NodePort 접근 예시입니다.

```bash
# Frontend
open http://localhost:30300

# Backend health
curl http://localhost:30880/health
```

### 12.2 운영형 Kubernetes 배포 흐름

운영형 배포는 이미지 빌드, registry push, image tag 반영, Kustomize apply 순서로 진행합니다.

```bash
cd axis-infra

# 1. 현재 kubectl context 확인
kubectl config current-context
kubectl auth can-i create deployment -n <NAMESPACE>

# 2. 이미지 빌드 및 push
docker build --platform=linux/amd64 -t <REGISTRY>/<PROJECT>/axis-frontend:<IMAGE_TAG> ../axis-frontend
docker build --platform=linux/amd64 -t <REGISTRY>/<PROJECT>/axis-backend:<IMAGE_TAG> ../axis-backend
docker build --platform=linux/amd64 -t <REGISTRY>/<PROJECT>/axis-ai:<IMAGE_TAG> ../axis-ai

docker push <REGISTRY>/<PROJECT>/axis-frontend:<IMAGE_TAG>
docker push <REGISTRY>/<PROJECT>/axis-backend:<IMAGE_TAG>
docker push <REGISTRY>/<PROJECT>/axis-ai:<IMAGE_TAG>

# 3. imagePullSecret 적용
kubectl create secret docker-registry registry-creds \
  --docker-server=<REGISTRY> \
  --docker-username=<REGISTRY_USER> \
  --docker-password=<REGISTRY_PASSWORD> \
  -n <NAMESPACE> \
  --dry-run=client -o yaml | kubectl apply -f -

# 4. 애플리케이션 Secret 적용
kubectl create secret generic axis-secrets \
  --from-literal=DATABASE_URL='<POSTGRES_DSN>' \
  --from-literal=SPRING_DATASOURCE_URL='<SPRING_POSTGRES_JDBC_URL>' \
  --from-literal=SPRING_DATASOURCE_USERNAME='<POSTGRES_USER>' \
  --from-literal=SPRING_DATASOURCE_PASSWORD='<POSTGRES_PASSWORD>' \
  --from-literal=QDRANT_API_KEY='<QDRANT_API_KEY>' \
  --from-literal=OPENAI_API_KEY='<OPENAI_API_KEY>' \
  --from-literal=JWT_SECRET='<JWT_SECRET>' \
  --from-literal=CRON_INTERNAL_TOKEN='<CRON_INTERNAL_TOKEN>' \
  -n <NAMESPACE> \
  --dry-run=client -o yaml | kubectl apply -f -

# 5. Kustomize dry-run
kubectl kustomize k8s/overlays/<ENV> > /tmp/axis-k8s.yaml
kubectl apply --dry-run=server -f /tmp/axis-k8s.yaml

# 6. 실제 적용
kubectl apply -k k8s/overlays/<ENV>

# 7. 배포 상태 확인
kubectl -n <NAMESPACE> rollout status deployment/axis-frontend
kubectl -n <NAMESPACE> rollout status deployment/axis-backend
kubectl -n <NAMESPACE> rollout status deployment/axis-ai
kubectl -n <NAMESPACE> get ingress,svc,pod,pvc,cronjob
```

운영 환경에서는 위의 `kubectl create secret generic --from-literal` 방식보다 Secret Manager, External Secrets Operator, Sealed Secrets 같은 도구를 사용하는 것이 안전합니다.

### 12.3 운영 점검 명령

```bash
# 전체 리소스
kubectl -n <NAMESPACE> get all

# 로그
kubectl -n <NAMESPACE> logs deployment/axis-backend --tail=200
kubectl -n <NAMESPACE> logs deployment/axis-ai --tail=200
kubectl -n <NAMESPACE> logs deployment/axis-frontend --tail=200

# 헬스체크
kubectl -n <NAMESPACE> port-forward svc/axis-backend 8080:8080
curl http://localhost:8080/health

# AI 서버 내부 헬스체크
kubectl -n <NAMESPACE> port-forward svc/axis-ai 8001:8001
curl http://localhost:8001/health

# 수집 파이프라인 수동 트리거
kubectl -n <NAMESPACE> create job --from=cronjob/axis-cron-ingestion-a axis-ingestion-manual-001
kubectl -n <NAMESPACE> logs -f job/axis-ingestion-manual-001

# 롤아웃 재시작
kubectl -n <NAMESPACE> rollout restart deployment/axis-backend
kubectl -n <NAMESPACE> rollout restart deployment/axis-ai
kubectl -n <NAMESPACE> rollout restart deployment/axis-frontend
```

### 12.4 Kubernetes 리소스 구성

| 리소스        | 설명                                             |
| ------------- | ------------------------------------------------ |
| Deployment    | `axis-frontend`, `axis-backend`, `axis-ai` |
| Service       | Frontend, Backend, AI 서버 내부 통신             |
| ConfigMap     | 비밀이 아닌 설정값                               |
| Secret        | DB, API key, JWT, Cron token 등 민감값           |
| PVC           | 카드뉴스 이미지와 모델 캐시 등 저장소            |
| CronJob       | 수집, 브리핑, 약한 신호, 프로필 갱신, 평가 작업  |
| HPA           | Frontend/Backend 수평 확장                       |
| NetworkPolicy | 서비스 간 접근 범위 제한                         |
| Ingress       | 외부 진입점                                      |

## 13. 보안 및 공개 범위

이 문서는 공개용 소개 문서이므로 다음 정보는 의도적으로 제외했습니다.

| 제외 항목                              | 이유                          |
| -------------------------------------- | ----------------------------- |
| 실제 API Key, Access Token, JWT Secret | 외부 시스템 접근 권한 보호    |
| 실제 DB 비밀번호와 DSN                 | 데이터베이스 접근 보호        |
| 실제 registry 계정과 비밀번호          | 이미지 저장소 접근 보호       |
| 실제 운영 도메인과 내부 ALB 주소       | 인프라 노출 최소화            |
| 실제 수신자 이메일 목록                | 개인정보 및 조직 정보 보호    |
| 내부 의사결정 문서 세부 내용           | 공개 범위 밖의 전략 정보 보호 |

개발/운영 원칙은 다음과 같습니다.

1. `.env`, `secret*.yaml`, 인증서, private key는 커밋하지 않습니다.
2. 공개 문서에는 실값 대신 placeholder를 사용합니다.
3. AI가 생성한 결과는 출처와 근거를 함께 저장합니다.
4. Frontend는 Python AI 서버를 직접 호출하지 않고 Backend API를 경유합니다.
5. DB schema 변경은 Flyway migration으로 추적합니다.
6. 운영 Secret은 Kubernetes manifest에 평문으로 저장하지 않는 것을 원칙으로 합니다.

## 14. 개발 성숙도 목표

AXIS는 단순 데모가 아니라 전략기획 업무에 실제로 연결 가능한 서비스형 구조를 목표로 합니다.

| 성숙도 관점    | 적용 방식                                                        |
| -------------- | ---------------------------------------------------------------- |
| 문제 적합성    | 전략기획자의 데스크 리서치 시간을 줄이는 명확한 업무 문제에 집중 |
| 데이터 신뢰성  | 원문, 파싱 결과, Evidence Payload를 함께 저장                    |
| 확장성         | 수집 소스, Peer사, 분석 Agent, 화면을 모듈 단위로 확장           |
| 운영성         | Docker/Kubernetes, health check, CronJob, rollout 명령 체계화    |
| 계약 기반 개발 | OpenAPI를 기준으로 Frontend와 Backend 계약 관리                  |
| 보안           | Secret 분리, 내부 API 경유, 공개 문서의 민감 정보 제외           |
| 검증           | pytest, JUnit, API smoke test, type-check 기반 품질 관리         |

## 15. 향후 확장 방향

| 방향                          | 설명                                                              |
| ----------------------------- | ----------------------------------------------------------------- |
| 더 많은 Peer사와 글로벌 기업  | 국내 Peer 중심에서 글로벌 AI/DX 기업까지 모니터링 확장            |
| 약한 신호 탐지 고도화         | 채용, 특허, 공시, 반복 키워드를 결합한 선행 신호 탐지             |
| 사용자별 관심사 Customization | 조직/직무/사업 영역별로 의미 있는 뉴스 기준을 다르게 적용         |
| 시사점 품질 평가              | AI 시사점의 근거성, 실행 가능성, 전략 적합성을 평가하는 루프 강화 |
| 운영 관측성                   | 비용, 토큰 사용량, 실패율, 크롤러 성공률, 품질 점수 대시보드화    |
| Human-in-the-loop             | 전략기획자의 피드백을 카드 품질 개선과 필터링 정책에 반영         |

---

AXIS는 공개 웹 데이터와 AI 분석 파이프라인을 결합해 전략기획자의 반복 리서치 시간을 줄이고, 빠르게 변화하는 시장과 Peer사의 움직임을 더 일찍 감지하기 위한 AI Transformation 사례입니다.
