# AWS 서버 문서

## 상위 정책

- [서버 공통 정책](../Policy-Server.md) — 기본 구성의 공통 요구사항.
- [전체 클라우드 공통 정책](../../Common/README.md) — 작성 범위 정리, 세부 정책 미작성.

## 문서 목록

| 유형 | 문서 | 상태 |
| --- | --- | --- |
| Policy | [EC2 정책](Policy-EC2.md) | 기본 구성 검토 초안 |
| Standard | `Standard-EC2.md` | 미작성 — 기본값·생성 방식 확인 후 작성 |
| Technical | `Technical-ENA-Network-Performance.md` | 미작성 — ENA·플랫폼 한도·커널·진단·튜닝 |
| Technical | `Technical-EBS-Storage-Performance.md` | 미작성 — IOPS·처리량·지연·OS·검증 |
| Technical | `Technical-Nitro-Platform.md` | 미작성 — 플랫폼·드라이버·장치 식별·지원 조건 |
| Runbook | 주제별 `Runbook-*.md` | 미작성 — 생성·교체·증설·장애 대응 |

## 적용 범위

| 항목 | 협의 결과 |
| --- | --- |
| 환경 | `poc` / `sbx` / `dev` / `beta` / `prd` |
| OS | Linux |
| 관리 형태 | 개별 EC2 인스턴스 |
| 제외 | ASG·EKS·ECS 관리 인스턴스 — 별도 정책 대상 |
| 적용 시점 | 정책 시행 이후 신규 생성부터 적용. 기존 인스턴스 소급 적용 제외 |

## 작성 순서

| 순서 | 논의 범위 | 산출물 |
| --- | --- | --- |
| 1 | 적용 범위·생성 경로·AMI·인스턴스 유형 | Policy 기본 구성 + 결정 목록 |
| 2 | 관리 접근·IMDS·IAM·패치·암호화 | Policy 보안·데이터 보호 |
| 3 | CPU·메모리·ENA·EBS·쿼터·Nitro | Policy 성능 기준 + Technical |
| 4 | 개별 EC2 배치·상태 확인·장애 대응·교체 | Policy 가용성·장애 대응 |
| 5 | 지표·로그·장애·백업·복구·폐기 | Policy 운영 기준 |
| 6 | 승인된 기준을 생성 설정으로 매핑 | Standard |
| 7 | 실제 작업·중단·복구 절차 검증 | Runbook |

## 작성 경계

- 공통 정책: 명명·태깅·소유권·중요도·서비스 수준의 정의.
- 서버 공통 정책: CSP에 독립적인 생성·이미지·용량·준비 완료 요구사항.
- EC2 정책: 서버 공통 기준의 AWS 구현·고유 제약·추가 통제.
- Standard: 정책에 대응하는 생성 기본값·프로파일·적용 위치.
- Technical: 공식 지원 조건·기술적 근거·실측·튜닝.
- Runbook: 운영자가 수행하는 실행·검증·롤백 절차.
- 초안의 제안은 승인 전까지 적용 기준으로 확정하지 않음.

## OS 표준 구성

- [서버 OS 표준 구성](../Standard-OS.md) — 공통 설정 및 CSP별 이미지 위치·선택 규칙.
- 사용자 지정값과 미정 항목을 구분한 초안. 실제 이미지·OS 설정 검증은 미실행.
