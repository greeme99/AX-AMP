# AX-AMP

AX-AMP는 일반 운영 관리자 전용 관리 포털(Admin Management Portal)로, AX-EP Mother 모듈(IMP·AMP·HRP) 중 하나다.

## 구성

| 영역 | 위치 | 비고 |
|---|---|---|
| Backend | `services/ax-amp` | Rust 2021 · Axum · sqlx, 포트 `4120`(`127.0.0.1`) |
| Frontend | `portal/amp.html`, `portal/mother-portal.css` | 통합 포털 `:3010/amp.html` 연동 |
| DB | PostgreSQL `:15432`, 스키마 `amp` | `hr_user_sync`, `hr_dept_sync` 등 |
| Master Sync | HRP(`:4130`) 사원(`employee.synced`) 및 부서(`department.synced`) 이벤트 수신 | — |

## 실행 및 검증

```bash
# Rust 서비스 단위 테스트 및 기동 (:4120)
cd services/ax-amp
cargo test
PORT=4120 DATABASE_URL="postgresql://greeme:CHANGE_ME@127.0.0.1:15432/axedp" cargo run
```

전사 통합 기동 시 루트 `start-wsl-all.sh`의 `start_mother_rust ax-amp 4120`으로 실행된다.
