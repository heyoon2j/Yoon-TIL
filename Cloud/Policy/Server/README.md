# Server 문서

## 공통 및 CSP별 문서

| 범위 | 문서 | 역할 |
| --- | --- | --- |
| 전사 공통 | [Common](../Common/README.md) | 명명·태깅·소유권·중요도·서비스 수준 |
| 서비스 공통 | [Policy-Server.md](Policy-Server.md) | CSP에 독립적인 서비스 요구사항 |
| OS 표준 구성 | [Standard-OS.md](Standard-OS.md) | OS·이미지·계정·DNS·NTP·패키지·로그·서비스·Agent |
| AWS | [aws](aws/README.md) | AWS 고유 요구사항·구현·기술·운영 |
| GCP | [gcp](gcp/README.md) | GCP 고유 요구사항·구현·기술·운영 |
| KakaoCloud | [kc](kc/README.md) | KakaoCloud 고유 요구사항·구현·기술·운영 |

## 작성 규칙

- CSP 디렉토리: `aws`, `gcp`, `kc`. 추가 CSP는 소문자 식별자로 확장.
- 공통 정책: `Policy/Server/Policy-Server.md`.
- CSP별 문서: `Policy/Server/<csp>/<유형>-<리소스 또는 주제>.md`.
- 최대 문서 깊이: `Policy` 기준 3. CSP 아래에 리소스 디렉토리 추가 금지.
- 문서 접두어: `Policy-`, `Standard-`, `Technical-`, `Runbook-`.
