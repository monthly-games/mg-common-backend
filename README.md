# mg-common-backend

Firebase Functions, Cloud Run 기반 공통 백엔드 코드

## 구조

```
mg-common-backend/
  ├─ firebase_functions/
  │   ├─ src/
  │   │   ├─ auth/           # 인증 관련 Functions
  │   │   ├─ economy/        # 재화 관리 Functions
  │   │   ├─ gacha/          # 가챠 시스템 Functions
  │   │   └─ telemetry/      # 텔레메트리 수집
  │   ├─ test/
  │   └─ package.json
  ├─ cloud_run/
  │   ├─ balance_simulator/  # 밸런스 시뮬레이터 서비스
  │   └─ batch_jobs/         # 배치 작업 서비스
  ├─ shared/
  │   └─ firestore_schemas/  # 공통 Firestore 스키마 JSON
  ├─ docs/
  │   └─ api/
  │       └─ openapi.yaml
  ├─ .github/workflows/ci.yml
  └─ README.md
```

## 주요 기능

### Firebase Functions

- **auth**: 사용자 인증, 세션 관리
- **economy**: 재화 획득/소비, 트랜잭션 처리
- **gacha**: 가챠 확률 계산, 결과 저장
- **telemetry**: 게임 이벤트 수집

### Cloud Run Services

- **balance_simulator**: 게임 밸런스 시뮬레이션
- **batch_jobs**: 일일/주간 배치 작업

## 사용법

### 게임 레포에서 submodule로 추가

```bash
git submodule add git@github.com:monthly-games/mg-common-backend.git common/backend
```
