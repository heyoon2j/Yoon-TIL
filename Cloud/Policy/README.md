# 리소스별 정책

## 디렉토리 구성

| 계층 | 경로 | 역할 |
| --- | --- | --- |
| 전체 클라우드 공통 | `Policy/Common/` | 환경·태깅·명명·소유권·중요도·서비스 수준 |
| 공통 템플릿 | `Policy/Templates/` | 네 가지 문서 유형의 작성 양식 |
| 서비스 공통 | `Policy/<서비스>/Policy-<서비스>.md` | CSP에 독립적인 서비스 요구사항 |
| CSP별 문서 | `Policy/<서비스>/<csp>/<유형>-<대상 또는 주제>.md` | CSP 고유 요구사항·구현·기술·운영 |

- 문서 깊이: 기본 2, CSP별 문서는 최대 3.
- CSP 식별자: `aws` = AWS, `gcp` = GCP, `kc` = KakaoCloud.
- 추가 CSP: 각 서비스 아래에 소문자 식별자 디렉토리 추가.
- CSP 아래에 리소스 디렉토리를 추가하지 않고 파일명으로 구분.
- 각 `README.md`: 문서 목록·읽는 순서·작성 상태 관리.
- 미작성 서비스·CSP: 디렉토리와 문서 틀만 마련. 운영 기준 확정으로 취급하지 않음.

## 문서 유형과 파일명 규칙

파일명은 영어와 하이픈을 사용하여 `<유형>-<대상 또는 주제>.md`로 작성합니다.
문서 제목과 본문은 한글로 작성하며, 기술명과 설정명은 원문을 유지합니다.
파일명에 순서 번호는 넣지 않고, 읽는 순서와 문서 간 관계는 각 `README.md`에서 관리합니다.

| 유형 | 접두어 | 작성 범위 | 파일명 예시 |
| --- | --- | --- | --- |
| 정책 | `Policy-` | 준수 원칙, 요구사항, 허용 범위, 검증 기준, 예외 | `Policy-EC2.md` |
| 표준 구성 | `Standard-` | 생성용 기본 템플릿, 설정값, 적용 위치, 생성 후 검증 | `Standard-EC2.md` |
| 기술 상세 및 튜닝 | `Technical-` | 동작 원리, 플랫폼 제약, 병목 진단, 튜닝, 성능 검증 | `Technical-ENA-Network-Performance.md` |
| 운영 런북 | `Runbook-` | 작업 전제조건, 실행 순서, 성공 판정, 롤백, 장애 대응 | `Runbook-EBS-Volume-Expansion.md` |

정책과 표준 구성은 리소스 단위로 작성하고, 기술 상세와 운영 런북은 주제별로 분리합니다.
정책에서 정한 기준을 표준 구성에 반영하고, 기술 상세에서 근거와 조정 방법을 설명하며,
운영 런북에서 실제 작업 절차를 제공합니다. 중복 설명은 관련 문서 참조로 대체합니다.

| 기준 | 관리 위치 | 작성 방식 |
| --- | --- | --- |
| 전체 클라우드 공통 기준 | `Common/` | 조직 공통 원칙·등급·명명·태깅 정의 |
| 서비스 공통 기준 | 각 서비스 루트 | 달성할 요구사항·판정 기준 정의 |
| CSP별 적용 | 각 서비스의 `aws/`, `gcp/`, `kc/` | 상위 통제 ID 참조·구현 매핑·고유 통제 추가 |
| 미지원·차이 | CSP별 문서 | 지원 조건·대체 통제·예외·잔여 위험 기록 |

- 동일한 요구사항을 CSP별 문서에서 중복 정의하지 않음.
- CSP 기능 차이를 이유로 공통 요구사항을 암묵적으로 완화하지 않음.

다음은 깊이 3을 사용하는 문서 경로 예시입니다. 실제 문서는 필요에 따라 추가합니다.

```text
Policy/Common/README.md
Policy/Server/Policy-Server.md
Policy/Server/aws/Policy-EC2.md
Policy/Server/aws/Standard-EC2.md
Policy/Server/aws/Technical-ENA-Network-Performance.md
Policy/Server/aws/Technical-EBS-Storage-Performance.md
Policy/Server/aws/Runbook-EBS-Volume-Expansion.md
```

## 공통 템플릿과 작성 원칙

| 유형 | 템플릿 |
| --- | --- |
| 정책 | [Policy-Template.md](Templates/Policy-Template.md) |
| 표준 구성 | [Standard-Template.md](Templates/Standard-Template.md) |
| 기술 상세 및 튜닝 | [Technical-Template.md](Templates/Technical-Template.md) |
| 운영 런북 | [Runbook-Template.md](Templates/Runbook-Template.md) |

- 작성 방식: 표·체크리스트·설정 및 명령 예시 우선.
- 서술형: 기술적 근거, 인과관계, 주의사항에 필요한 경우만 짧게 사용.
- 템플릿 위치: `Policy/Templates/` — 문서 깊이 2.
- 미정 항목: `결정 필요` + 결정 담당자 + 목표일. 임의의 기본값·임계치·SLA 입력 금지.
- 비적용 항목: `N/A` + 사유. 검토하지 않은 항목과 구분.
- 예시: 형식 참고용. 조직에서 승인한 운영 기준으로 취급하지 않음.
- 공통 기준: 태깅·명명·소유권·중요도·서비스 수준은 공통 정책을 참조하고 리소스별 중복 정의 금지.
- 설정값: 공급자 기본값·조직 표준값·워크로드별 선택값을 구분.
- 수치: 단위·적용 조건·출처·확인일을 함께 기록.
- 검증: 미실행·성공·실패·비적용을 구분하고 증적을 연결.
- 문서 상태: 초안·검토 중·승인·폐기. 승인자·시행일 확인 전 승인 상태 지정 금지.
- 보안: 자격증명·개인정보·운영 데이터는 예시와 증적에 직접 기재하지 않음.

## 공통 정책

- [전체 클라우드 공통 정책](Common/README.md) — 작성 범위 정리, 세부 정책 미작성.

## 서비스 목록

- [Server](Server/README.md)
- [Network](Network/README.md)
- [Cache](Cache/README.md)
- [ObjectStorage](ObjectStorage/README.md)
- [FileStorage](FileStorage/README.md)
- [CDN](CDN/README.md)
- [Opensearch](Opensearch/README.md)
- [AI](AI/README.md)
