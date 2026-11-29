# Autonomous AI-Assisted Asset Management System

**Independent project | Investment research · AI-assisted development · Product exploration**  
**Status:** Operational prototype, under active development · 2026-11-29

[Interactive portfolio (GitHub Pages)](https://godtang-blip.github.io/investment-research-portfolio/) · [Integrated portfolio](../README.md)

## Project overview

개인 투자 연구의 반복 비용을 줄이기 위해 전략 연구, 독립 검증, 모의운용, 운영 모니터링을 연결하는 AI 기반 시스템을 기획하고 구축하고 있습니다. 연구 인프라에서 확보한 금융정보 처리 역량을 외부 사용자용 서비스 프로토타입으로 확장하고 있습니다.

**My role:** 문제 정의, 프로젝트 방향 및 우선순위 설정, AI 에이전트 활용 개발, 검증 기준 수립, 실제 운영 결과 확인, 장애 진단 및 개선 의사결정. 코드 구현에 AI를 활용하며 모든 코드를 직접 작성했다고 주장하지 않습니다.

## Architecture

```mermaid
flowchart TD
    A[Data quality & rights] --> B[Research hypotheses & evaluation]
    B --> C[AI-assisted development & independent validation]
    C --> D[Paper operation & monitoring]
    D --> E[Failure evidence & approved task supply]
    E --> B
    E --> C
    D --> F[Investment Operations Console]
    B -. Product exploration .-> G[AI Financial Research Terminal]
```

- **Research & development:** 데이터 품질·권리 검토, 가설 및 기준 전략 비교, 독립 검증, 실패 기록과 승인 과제 공급.
- **Paper operation:** 독립 모의계좌와 일간·주간 보고. 실제 주문·투자 성과 입증과 구분.
- **Investment Operations Console:** 메시징 기반 연구개발·운영·자원·검증 현황 조회.
- **AI Financial Research Terminal:** 외부 사용자용 금융정보 서비스 프로토타입. 초기 접근권 부여 단계이며 이용 경험·수요·지불 의사는 미검증.

**Environment:** Python, Windows / WSL, Docker, Git / GitHub Actions, Ollama, Telegram, AI development agents.

## Verified progress — 2026-11-29

| Evidence | Status | Scope |
|---|---|---|
| 4/4 operational command responses within 3 seconds | Verified on device | Latest deployment acceptance; health and progress twice each |
| 3/6 development projects connected | Verified on device | 3 approved batches supplied; no new native candidate at diagnosis |
| Background development worker | Verified on device | Scheduled hidden execution; reboot recovery pending |
| 81 targeted tests | Development report | Latest deployed revision; not proof of all features |
| 16/16 independent Docker cases | Reference implementation | Two BTC-related contracts; actual production defect correction not yet verified |
| Existing local model development evidence | Prior verified evidence | Prior Qwen review candidate with independent Docker validation |
| New model dispatch | Blocked at diagnosis | Task difficulty 2, approved agent level 1, zero new attempts |
| Historical research | Partial | Existing development evaluation 1; no confirmed new independent OOS pass |
| Shared AI pool | Connected | Research reservations observed; new development reservations 0 at diagnosis |
| User and market validation | Pending | No established repeat usage, customer demand or willingness to pay |

운영 인수 결과는 4개 통과, 4개 대기입니다. 이는 전체 프로젝트 완성률 또는 투자 성과가 아닙니다. 테스트·운영·연구 증거는 범위가 다르므로 합산하지 않습니다.

## Engineering case studies

**1. Deployment is not operational success.** Windows 예약 수신기가 보고 파일에 접근하지 못해 오류를 반환했습니다. 권한 오류 경로를 확인하고 파일 교체와 읽기 검증을 보완했습니다. 최신 실기에서 권한 접근 및 원자적 교체 2회, 운영 응답 4/4를 확인했습니다. 날짜 전환과 재부팅 장기 검증은 대기 중입니다.

**2. Task supply is not productive autonomy.** 승인 과제를 상시 워커에 연결했으나 신규 호출이 발생하지 않았습니다. 진단 결과 모델 수준과 과제 난이도의 불일치를 확인했습니다. 모델 능력 독립 검증, 오류 상태 구분, 배포 전 계약 호환성 검사 개선을 추진하고 있습니다. 후속 개발에서 BTC 검증 계약의 형식 불일치도 확인됐으며 해당 수정은 아직 배포·실기 검증 전입니다.

## Product exploration

- Customer hypothesis: 금융정보 탐색·비교의 반복 비용과 정보 품질 판단 부담을 줄일 수 있는가?
- Value hypothesis: 조회·분석·검증 상태를 통합한 인터페이스가 실제 사용자의 시간을 절약하는가?
- Next experiments: 고객 문제 인터뷰, 핵심 기능의 완료율·재사용 빈도, 정보 품질, 운영 원가, 지불 의사 및 데이터 사용 권리 검토.
- Expansion hypotheses: 금융정보 서비스, 리서치 지원, 전략 검증 인프라, 반복 연구개발 자동화. 모두 별도의 사업성 검증이 필요합니다.

## Next milestones

1. 신규 실제 개발 후보의 독립 검증과 후속 신규 과제 자동 공급.
2. 승인된 실제 금융 데이터 연구 평가 및 독립 OOS/홀드아웃 검증.
3. 전체 프로젝트 연동, 내부 보고 통합, 사용자 활동 기반 자원 제어 및 재부팅 복구 검증.
4. 외부 서비스의 핵심 사용자 경험과 사업 가설 검증.

## Disclosure & evidence

Source basis: 2026-11-29 Windows operational acceptance log, runtime diagnostic, messaging output and release handoff. The interactive HTML portfolio provides an offline reconstruction of selected operating records, not a live service. Source code, exact strategies, access credentials and private operating details are intentionally excluded. No real orders or validated investment returns are claimed. No product-market fit, monetization or complete autonomy is claimed.
