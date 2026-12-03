# ColdGuard CI

## 실행 환경 및 공통 이미지

main을 대상으로 한 PR, main 브랜치의 push, 수동 실행(`workflow_dispatch`) 시 GitHub에서 제공하는 Ubuntu 실행기가 동작합니다.

Python 3.12 환경에서 다음 명령으로 운영 환경에 연결하지 않고 단위 테스트를 실행합니다.

```bash
python -m unittest discover -s tests -v
```

저장소 최상위에 새로 추가한 Dockerfile로 공통 이미지 하나를 빌드합니다. 기존 저장소에는 해당 Dockerfile이 없었습니다.

서비스에 따라 실행 명령을 다음과 같이 지정합니다.

```bash
python -m collector.data_collector
python -m controller.controller_svc
python -m field_web.field_web
```

이 이미지에서는 `main.py`나 시뮬레이터를 실행하지 않습니다. 실행에 필요한 인증정보, CA 인증서, 쓰기 가능한 상태 볼륨은 배포 환경에서 제공해야 합니다. CI 자체는 시설에 접근하거나 시설 서비스를 배포하지 않습니다.

## 보고서 및 실패 처리

보고서는 다음 경로에서 다운로드합니다.

```text
Actions → ColdGuard CI → 해당 실행 → Artifacts → ci-evidence-*
```

검사 도구 설치나 네트워크 오류를 확인하려면 해당 실행의 메뉴에서 전체 Actions 로그를 다운로드합니다.

Artifact에는 다음 자료가 포함됩니다.

- 검사 성공 시 필터링하지 않은 전체 JSON 보고서
- 보안 정책 판정 결과
- 빌드 및 테스트 로그
- 소스 커밋과 실행 URL
- 실행 시각
- 이미지 ID와 검사 도구 버전

JSON 보고서가 생성되지 않은 경우에는 그 사실을 명시적으로 기록합니다. **보고서가 없다는 것은 취약점이 없다는 뜻이 아닙니다.**

Trivy의 종료 코드 0 설정은 보고서를 생성하기 위한 용도입니다. 검사 도구 자체에 오류가 발생하면 해당 단계는 실패합니다.

별도의 Python 정책 판정 프로그램은 다음 종료 코드를 반환합니다.

| 종료 코드 | 의미 |
|---:|---|
| 1 | 차단 대상 HIGH·CRITICAL 취약점 발견 |
| 2 | 유효하지 않은 입력 |

두 오류 모두 무시하지 않고 실패로 처리합니다.

PR 실행에서는 ECR 게시 digest를 기록하지 않습니다. main 실행에서는 실제 게시한 이미지의 ECR digest를 다음 파일에 기록합니다.

```text
reports/published-images.csv
```

Artifact 업로드가 실패한 경우에도 CI는 실패합니다.

## 취약점 예외 처리

`ci/security/exceptions.json`은 빈 목록으로 시작합니다. 예시 CVE라고 해서 자동으로 승인되지 않습니다.

각 예외에는 다음 항목이 필요합니다.

```text
id
package
installed_version
target
image_id
approved_by
approval_issue
reason
mitigation
expires_at
services
```

`expires_at`은 `YYYY-MM-DD` 형식을 사용합니다.

하나의 공통 이미지를 사용하므로 `services`에는 다음 서비스가 모두 포함돼야 합니다.

```text
collector
controller
field-web
central-worker
control-api
control-ui
```

예외는 지정한 만료일의 UTC 00:00부터 만료됩니다. 이미지 ID가 변경되면 다시 검토해야 합니다.

승인 필수 항목이 누락되면 예외를 허용하지 않습니다. 만료됐거나 다른 이미지에 해당하는 예외는 취약점을 제외하는 데 사용하지 않습니다.

승인 정보는 검토 증적이며, 승인자의 신원을 인증하는 수단은 아닙니다. Workflow·정책 판정 코드·예외 파일의 변경은 병합 전에 보안 검토자의 승인을 받아야 합니다.

브랜치 보호와 필수 리뷰 조건은 저장소 관리자와 함께 설정합니다. CI가 저장소 설정을 변경하지는 않습니다.

## 검증 범위 및 한계

`tests/test_ci_gate.py`는 실제 CVE나 검사 도구 출력 대신 가상의 취약점 데이터를 사용합니다.

다음 항목을 시험합니다.

- 정상 판정
- HIGH·CRITICAL 차단
- 유효한 예외와 만료된 예외
- 예외 적용 범위
- 유효하지 않은 보고서

실제 이미지에 대한 Trivy 검사는 별도의 Workflow 단계에서 수행합니다.

로컬 단위 테스트 통과만으로 Docker 빌드, 취약점 DB 다운로드 실패, 네트워크 시간 초과까지 Actions에서 검증됐다고 판단하지 않습니다.

초기 로컬 검증에서는 Python 3.12로 테스트 33개가 통과했습니다. 취약한 이미지의 검사를 통과시키기 위해 정책 판정 기능을 끄지 마세요. 개별 보안 승인을 요청하거나 의존성을 업데이트해야 합니다.

참고 자료:

- [Trivy Action](https://github.com/aquasecurity/trivy-action)
- [Trivy 필터링 설정](https://trivy.dev/docs/latest/configuration/filtering/)

## 검사 도구 설치 및 로그 보관

검사 도구 설치와 검사 과정의 표준 출력·표준 오류를 다음 파일로 보관합니다.

```text
trivy-install.log
trivy-scan.log
```

Trivy v0.76.0은 릴리스 압축 파일로 설치하며, 공개된 SHA256 체크섬을 확인합니다. GitHub Actions에서 사용하는 Action 버전은 커밋 SHA로 고정합니다.

검사 프로세스 테스트에서는 종료 코드 1 또는 124를 반환하는 가짜 실행 파일을 사용합니다. 실제 네트워크 단절이나 실제 시간이 경과하는 시간 초과를 재현하는 시험은 아닙니다.

세 시설 서비스가 하나의 이미지를 사용하므로 예외 목록을 공유합니다. 이미지를 분리하면 예외 목록도 구분해야 합니다. 병합 전 보안 검토가 필요합니다.

## 수동 실행

Workflow를 병합한 뒤 다음 경로에서 실행합니다.

```text
Actions → ColdGuard CI → Run workflow
```

병합 전에는 main을 대상으로 PR을 생성하면 검증이 실행됩니다.

## 기존 GHCR 이미지 검사

2026년 11월 28일부터 배포에는 GHCR을 사용하지 않습니다. 배포 이미지는 ECR에서 가져오며, ECR은 push 시 검사를 수행합니다.

```text
Workflow: .github/workflows/scan.yml
Actions 이름: Image Scan
```

6시간마다 UTC 기준 17분에 이미지 4종의 공개 태그를 모두 조회합니다.

새로 공개된 취약점도 탐지할 수 있도록 기존 태그를 다시 검사합니다. 이미지 게시를 즉시 감지하는 방식은 아니며, 해시 문자열의 사전순으로 최신 이미지를 선택하지도 않습니다.

수동 실행의 태그 입력은 선택 사항입니다.

- 입력하지 않으면 모든 태그를 검사합니다.
- 태그를 입력하면 이미지 4종 모두에 해당 태그가 있어야 합니다.
- 자동 실행에서는 서비스마다 태그가 달라도 처리합니다.
- `ba2937`과 같은 태그도 허용합니다.

태그 조회 시 페이지 나누기를 처리합니다. 네트워크 오류나 필요한 태그 누락은 실패로 처리합니다. 작업 조합이 256개를 넘으면 일부 이미지를 조용히 건너뛰지 않고 명시적으로 실패합니다.

최대 동시 실행 작업 수는 4개입니다. 예약 실행은 Workflow가 main에 병합돼 있어야 하며, GitHub 사정에 따라 지연될 수 있습니다.

각 작업은 실제 레지스트리 digest, 로컬 이미지 ID, OCI 라벨을 기록하고 해당 이미지 ID를 검사합니다.

검사 코드의 커밋과 이미지 소스의 커밋은 다릅니다. 이미지의 소스 버전을 확인하려면 게시자가 기록한 라벨이 필요합니다.

이 Workflow는 이미지 게시·배포를 수행하지 않으며 AWS 인증정보도 사용하지 않습니다. 예외 목록은 빈 상태로 시작합니다.

정책 변경에는 보안 검토가 필요합니다. 공통 정책 판정은 예외 승인 시 시설 서비스 3종 모두의 검토를 요구하며, 시뮬레이터 예외를 적용하려면 정책을 확장해야 합니다.

다음 형식의 Artifact를 다운로드합니다.

```text
published-service-tag-run-attempt
```

이 검사는 소스에서 이미지를 빌드하는 CI와 별도로 운영됩니다.

## 검토 후 실행 정책

- 최상위 Dockerfile로 공통 이미지를 한 번 빌드하고 검사합니다. 기본 실행 명령은 현장 웹입니다.
- 수집기는 `python -m collector.data_collector`, 제어기는 `python -m controller.controller_svc`로 실행 명령을 재정의합니다.
- main의 push와 main에서 수행한 수동 실행만 OIDC 인증과 ECR 게시를 수행합니다. PR에서는 검사만 수행합니다.
- Actions Variables에는 `AWS_REGION`, `AWS_ACCOUNT_ID`, `AWS_ROLE_ARN`을 등록합니다.
- Actions Secret에는 `DISCORD_WEBHOOK_URL`을 등록합니다.
- Discord 알림은 main의 신뢰된 스크립트를 사용합니다. 최초 PR에서는 main에 스크립트가 없어 알림이 실패할 수 있습니다.
- Secret이 없거나 알림 전송이 실패하면 알림 작업은 실패하지만, 원래 검사 작업의 결과는 유지합니다.
- ECR에 변경 불가능한 SHA 태그가 이미 있으면 매니페스트의 config digest와 검사한 로컬 이미지 ID를 비교합니다.
- 같은 이미지면 재사용하고, 다른 이미지면 실패합니다. 태그를 임의로 덮어쓰거나 `latest`로 게시하지 않습니다.
- 일부 저장소에 게시한 뒤 실패해도 동일 이미지로 재실행하면 나머지 저장소에 게시합니다.
- 재빌드로 이미지 ID가 달라졌다면 새 소스 커밋으로 다시 검사해야 합니다. 기존 태그를 삭제하지 마세요.
- `reports/published-images.csv`와 `published-*.json`에는 실제 ECR 조회 결과만 기록합니다.
- 정책·Workflow·예외 파일 변경은 보안 담당자 리뷰와 main 보호 규칙으로 통제해야 합니다.
- main 실행에서는 같은 이미지를 ECR 저장소 6개에 게시합니다.

```text
collector
controller
field-web
central-worker
control-api
control-ui
```

- `AUTO_CD_ENABLED=true`이면 `ci/update_deploy.py`가 비공개 `coldguard-deploy` 저장소의 중앙 앱 이미지와 시설 릴리스 기록을 갱신합니다.

```text
central-worker
control-api
facility/releases/site01.json
```

- 중앙 앱에는 Argo CD가 변경을 반영합니다.
- 시설 앱과 통제 UI는 `coldguard-iac`의 Ansible로 반영합니다.
- CI는 운영 MQTT·MySQL에 접속하지 않습니다.

## 로컬 검증 기록

- Windows Python 3.15: 테스트 40개 중 39개 통과, Linux 전용 1개 건너뜀
- Python 3.12 Linux 컨테이너: 네트워크를 차단한 상태에서 테스트 40개 모두 통과
- 최상위 Dockerfile의 `linux/amd64` 빌드 성공
- 검증 이미지 이름: `coldguard-ci-review:validation`

Actions의 Trivy 검사·ECR 게시·Discord 알림은 main 실행에서 동작합니다.

ECR 이미지 비교는 단일 플랫폼 매니페스트의 config digest를 기준으로 하며, CI 빌드는 `provenance=false`를 사용합니다.
