# demoApp 스크립트 레퍼런스

이 문서는 demoApp 저장소에서 사용하는 `.sh` / `.py` 스크립트의 목적·전제·대표 명령을 정리한 것입니다.
(2026-12-01 기준, `0.0.25`)

## 공통 전제

- Gradle wrapper(`gradlew`)와 Windows용 `.bat` 파일은 이 문서의 범위에서 제외했습니다.

- **JDK 21** (`/usr/lib/jvm/java-21-openjdk-amd64`), Gradle wrapper 사용
- **OpenBao namespace 필수**: KMS에 접근하는 스크립트는 `--namespace <NS>` 또는
  `BAO_NAMESPACE`(`VAULT_NAMESPACE`도 허용)가 없으면 안내 메시지와 함께 비정상 종료합니다.
- KMS 접속 환경 예시:

```bash
export BAO_ADDR=https://<openbao-host>:8200
export BAO_TOKEN=<token>
export BAO_CACERT=/path/to/ca.crt      # 사설 CA인 경우
export BAO_NAMESPACE=<namespace>
```

- 쓰기 작업(`--apply`, migrate 등)은 **운영자 토큰**이 필요합니다. 앱 토큰은 `transit/decrypt`,
  KV read만 가지며 KEK/DEK 로테이션 권한이 없습니다.
- 비밀값(토큰·DB 비밀번호·생성된 키)은 문서/로그/커밋에 남기지 마세요.

## 빠른 참조

| 스크립트 | 용도 | 대표 명령 |
|---|---|---|
| `build-with-env.sh` | JDK/Gradle 환경 설정 후 빌드 | `./build-with-env.sh` |
| `deploy.sh` | 빌드 후 운영 서버 배포·재기동 | `./deploy.sh` |
| `startapp.sh` | 운영 서버에서 앱 기동(scouter agent) | `/home/xaan/ws/demoBBS/startapp.sh` |
| `relink_prod_jar.sh` | 배포 jar로 symlink 교체·재기동 | `./relink_prod_jar.sh xaandemo-0.0.25.jar /home/xaan/ws/demoBBS/app /home/xaan/ws/demoBBS xaandemo-prod.jar` |
| `dek_ops_batch.sh` | DEK rotate/reencrypt 1회성 배치 | `./dek_ops_batch.sh board -` |
| `upload-to-github.sh` | GitHub 업로드 안내 출력(레거시) | `./upload-to-github.sh` |
| `openbao_keys.sh` | OpenBao 키셋 show/create/migrate/verify | `sh ./openbao_keys.sh show --namespace <NS> --mount myapp_service --base kms` |
| `bootstrap_kek_dek.py` | KEK/DEK 초기 키 생성 명령 출력 | `python3 bootstrap_kek_dek.py --namespace <NS>` |
| `bootstrap_blind_index_keys.py` | Blind index 키 생성 명령 출력 | `python3 bootstrap_blind_index_keys.py --namespace <NS>` |
| `migrate_dek_to_transit.py` | KV KEK → Transit KEK로 wrapped DEK 이관 | `python3 migrate_dek_to_transit.py --namespace <NS> --dry-run` |
| `decrypt_passwords.py` | 암호화 컬럼 분류/복호화 검증 | `python3 decrypt_passwords.py --namespace <NS> --show` |
| `import_sample_data.py` | 샘플 JSON 일괄 적재(암호화 포함) | `python3 import_sample_data.py --namespace <NS> --board board.json --users users.json --dry-run` |

---

## 1. 빌드 / 배포

### `build-with-env.sh`

JDK 21과 Gradle을 PATH에 설정한 뒤 `./gradlew clean build`를 실행합니다.

```bash
./build-with-env.sh
```

- 기본 경로(`JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64`, `GRADLE_HOME=/opt/gradle/gradle-8.14.5`)를
  가정하므로 다른 환경이면 스크립트 상단을 수정합니다.
- 테스트를 포함합니다. Vault/DB가 없는 환경에서는 `DemoApplicationTests.contextLoads()`가 실패할 수 있습니다.

### `deploy.sh`

`gradle clean build -x test` 후 운영 서버(`192.168.2.56`, user `xaan`)로 jar를 전송하고,
`relink_prod_jar.sh`로 symlink를 교체한 뒤 앱을 재기동합니다.

```bash
./deploy.sh
```

- `JAR_VERSION`(현재 `0.0.25`)이 스크립트에 고정되어 있으므로 버전 변경 시 함께 수정합니다.
- SSH 키 기반 접속이 설정되어 있어야 합니다.
- 운영 서버를 직접 변경하므로 실행 전 `git status`, 빌드 결과, 배포 대상 경로를 확인하세요.

### `startapp.sh`

운영 서버에서 scouter agent를 붙여 `xaandemo-prod.jar`를 백그라운드로 기동합니다.
로그는 `/home/xaan/ws/demoBBS/log/demoBBS-<날짜>.log`로 append 됩니다.

```bash
/home/xaan/ws/demoBBS/startapp.sh
```

- 운영 서버(192.168.2.56)의 고정 경로를 사용합니다.
- PID 파일을 관리하지 않으므로 중지/상태 확인은 서버의 `stopapp.sh`, `ps`, `ss`를 함께 사용합니다.

### `relink_prod_jar.sh`

`deploy.sh`/`deploy.bat`이 배포 후 호출하는 내부 헬퍼입니다. 실행 중인 앱이 내려가기를 기다린 뒤
`xaandemo-prod.jar` symlink를 새 버전 jar로 교체하고 앱을 시작합니다.

```bash
./relink_prod_jar.sh xaandemo-0.0.25.jar /home/xaan/ws/demoBBS/app /home/xaan/ws/demoBBS xaandemo-prod.jar
```

인자: `<jar_basename> <app_dir> <base_dir> <link_name>` — 보통 직접 실행하지 않고 `deploy.sh`를 사용합니다.

### `dek_ops_batch.sh`

웹 포트를 열지 않는 1회성 JVM으로 DEK rotate/reencrypt를 수행합니다.
`rotate`와 `reencrypt`는 **반드시 별도 실행**해야 합니다(같은 JVM에서 rotate 후 reencrypt 시 이전 버전 기준으로 동작).

```bash
# board 도메인 DEK rotate
./dek_ops_batch.sh board -

# board,user-pii 재암호화
./dek_ops_batch.sh - board,user-pii
```

- 인자: `[rotate-domain] [reencrypt-domains]`, 사용하지 않는 자리는 `-`
- 고정 경로 `/home/xaan/ws/demoBBS/xaandemo-prod.jar` 사용, 운영 서버에서 실행
- 상세 절차는 `KEY_ROTATION_RUNBOOK.md` 참고

### `upload-to-github.sh`

GitHub 업로드 절차를 화면에 출력하는 안내용 스크립트입니다(실제 push 수행 안 함).

```bash
./upload-to-github.sh
```

---

## 2. OpenBao 키 / 암호화 도구

### `openbao_keys.sh`

OpenBao의 키셋(Transit KEK, wrapped DEK, blind-index 키)과 정책/토큰을 조회·생성·이관·검증합니다.
POSIX sh + `bao` CLI만 사용합니다.

```bash
# 현재 키 레이아웃 조회 (읽기 전용)
sh ./openbao_keys.sh show --namespace service_a --mount myapp_service --base kms

# 신규 키셋 생성 (기본 dry-run, 실제 저장은 --apply)
sh ./openbao_keys.sh create --namespace service_a \
  --addr https://10.8.30.119:8200 --token "$BAO_TOKEN" \
  --mount myapp_service --base kms --apply

# 기존 서버에서 이관 (old namespace 필수)
sh ./openbao_keys.sh migrate --namespace service_a --old-namespace service_a \
  --addr https://<new>:8200 --token "$BAO_TOKEN" \
  --old-addr https://<old>:8200 --old-token "$OLD_BAO_TOKEN" \
  --mount myapp_service --base kms --apply

# 라운드트립 검증
sh ./openbao_keys.sh verify --namespace service_a --mount myapp_service --base kms
```

주요 옵션:

- `--namespace`, `--old-namespace` (필수/필수 for migrate)
- `--addr`, `--token`, `--old-addr`, `--old-token`
- `--mount`(기본 `ebiz_service`), `--base`(기본 `ebiz_db`), `--transit-key`(기본 `kek`)
- `--apply`(실제 쓰기), `--force`(기존 키 덮어쓰기 — 기존 데이터 복호화 불가)
- `--policy`, `--token-name`, `--token-ttl`, `--token-out` (create 시 정책/토큰 생성)

### `bootstrap_kek_dek.py`

KEK v1과 도메인별 DEK v1을 로컬에서 생성하고, OpenBao에 넣을 `vault kv put` 명령을 출력합니다.
스크립트 자체는 KMS에 접속하지 않습니다.

```bash
python3 bootstrap_kek_dek.py --namespace service_a
```

- 출력된 명령은 `BAO_NAMESPACE=service_a vault kv put ...` 형태로 namespace가 포함됩니다.
- plaintext KEK가 출력되므로 터미널 기록/로그를 남기지 마세요.
- 실행할 때마다 다른 키가 생성됩니다.

### `bootstrap_blind_index_keys.py`

전화번호/주민번호 검색용 HMAC blind-index 키 2개를 생성하고 `vault kv put` 명령을 출력합니다.

```bash
python3 bootstrap_blind_index_keys.py --namespace service_a
```

- 표준 라이브러리만 필요합니다.
- 키를 교체하면 `phone_blind_idx`/`id_no_blind_idx` 전체 재색인이 필요합니다.

### `migrate_dek_to_transit.py`

KV KEK로 감싼 wrapped DEK를 Transit(`transit/rewrap`/`encrypt`) 형식으로 이관합니다.
데이터(ciphertext) 자체는 건드리지 않습니다. **기본 동작이 실제 쓰기**이므로 먼저 `--dry-run`을 사용하세요.

```bash
# 미리보기
python3 migrate_dek_to_transit.py --namespace service_a \
  --addr https://<openbao>:8200 --token "$BAO_TOKEN" --dry-run

# 이관 (백업 파일 자동 생성)
python3 migrate_dek_to_transit.py --namespace service_a \
  --addr https://<openbao>:8200 --token "$BAO_TOKEN" \
  --backup ./dek_transit_backup.json
```

주요 옵션: `--mount`(기본 `ebiz_service`), `--base`(기본 `ebiz_db`), `--domains`(기본 `board,user-pii`),
`--transit-key`(기본 `kek`), `--backup`, `--dry-run`, `--namespace`

### `decrypt_passwords.py`

DB의 암호화 컬럼을 분류하고(BCrypt/envelope/legacy) 선택적으로 평문을 복호화해 검증합니다.
KMS에서 KEK/DEK를 읽으며, DB 접속 정보는 환경변수로 전달합니다.

```bash
export BAO_NAMESPACE=service_a
export DB_HOST=10.8.30.124 DB_PORT=5432 DB_NAME=myapp_db DB_USER=myapp DB_PASSWORD=...
export DB_SCHEMA=myapp

# 평문 마스킹(기본)
python3 decrypt_passwords.py

# 평문 표시
python3 decrypt_passwords.py --show

# KMS/DB 없이 자체 테스트
python3 decrypt_passwords.py --self-test
```

- `VAULT_TOKEN`(또는 `BAO_TOKEN`), namespace가 필요합니다(자체 테스트 제외).
- DB 기본값은 `limadb`/`postgres`/schema `ebiz`이므로 대상 환경에 맞게 지정합니다.
- `hvac`, `pycryptodome` 필요.

### `import_sample_data.py`

`board.json`/`users.json`의 평문 데이터를 앱과 동일한 형식으로 암호화(봉투 암호화 + blind index + BCrypt)해
DB에 적재합니다. `psql`의 `\copy`로 단일 트랜잭션 처리합니다.

```bash
export BAO_NAMESPACE=service_a

# 미리보기 (DB에 쓰지 않음)
python3 import_sample_data.py --board board.json --users users.json --dry-run

# 적재 (테이블이 비어 있을 때만)
python3 import_sample_data.py --board board.json --users users.json

# 기존 행 유지/추가, 초기화 후 적재
python3 import_sample_data.py --board board.json --users users.json --append
python3 import_sample_data.py --board board.json --users users.json --truncate
```

주요 옵션:

- `--namespace`(필수), `--vault-addr`, `--vault-token`/`--vault-token-file`, `--vault-cacert`
- `--mount`(기본 `myapp_service`), `--base`(기본 `kms`), `--transit-key`(기본 `kek`)
- `--db-host`, `--db-port`, `--db-name`, `--db-user`, `--db-password`/`--db-password-file`
- `--append`, `--truncate`, `--dry-run`, `--limit`

주의: `--truncate`는 기존 `users`/`board` 데이터를 삭제합니다. 운영 DB에는 사용하지 마세요.

---

## 공통 주의사항

- **namespace 누락은 오류**: KMS 스크립트는 namespace가 없으면 즉시 중단합니다. CI/배치에서도
  `BAO_NAMESPACE`를 명시하세요.
- **dry-run 우선**: `--apply`/`--truncate`/migrate는 먼저 미리보기로 대상 건수를 확인합니다.
- **토큰 최소 권한**: 조회/검증은 read+decrypt 토큰, 키 생성·이관·로테이션은 운영자 토큰을 사용합니다.
- **비밀값 취급**: `bootstrap_*` 출력에는 키 원문이 포함됩니다. 화면/로그를 정리하고 커밋하지 마세요.
- **운영 서버 경로**: `deploy.sh`, `startapp.sh`, `dek_ops_batch.sh`는 `192.168.2.56`의
  `/home/xaan/ws/demoBBS` 경로를 전제로 합니다.
