---
name: real-estate-orchestrator
description: "송파·강남 등 서울 아파트 가격 추이를 조사하고 매매·전세 타이밍을 분석하여 보고서를 작성하는 에이전트 팀 오케스트레이터. '아파트 가격 추이', '송파', '강남', '잠실', '대치', '압구정', '매매 타이밍', '전세 타이밍', '부동산 보고서', '실거래가', '재건축', '주택 매수 시기' 등이 언급되면 반드시 이 스킬을 사용. 후속 작업: 보고서 수정, 부분 재실행(시장 데이터만 갱신, 거시 환경만 갱신 등), 업데이트, 다시 실행, 이전 결과 보완, 특정 단지/지역 추가 분석 요청에도 반드시 이 스킬을 사용."
---

# Real Estate Orchestrator

서울 송파·강남 아파트 가격 추이 조사와 매매·전세 타이밍 분석을 위한 4인 에이전트 팀 오케스트레이터.

## 실행 모드: 에이전트 팀

> 4명의 전문가가 상호 데이터 참조와 토론으로 보고서 품질을 높이므로 에이전트 팀 모드를 사용한다.

## 에이전트 구성

| 팀원 | 에이전트 정의 | 역할 | 스킬 | 출력 |
|------|-------------|------|------|------|
| market-researcher | `.claude/agents/market-researcher.md` | 송파·강남 실거래가/시세/거래량 수집 | apartment-price-research | `_workspace/01_market_research.md` |
| macro-analyst | `.claude/agents/macro-analyst.md` | 금리/정책/입주물량/세제 환경 분석 | macro-environment-analysis | `_workspace/02_macro_analysis.md` |
| timing-strategist | `.claude/agents/timing-strategist.md` | 매매·전세 타이밍 신호 도출 | real-estate-timing-analysis | `_workspace/03_timing_strategy.md` |
| report-writer | `.claude/agents/report-writer.md` | 최종 통합 보고서 작성 | real-estate-report-writing | 최종 보고서 |

모두 빌트인 `general-purpose` 타입, model: `opus` 사용.

## 워크플로우

### Phase 0: 컨텍스트 확인

작업 디렉토리: `/Users/olive.kim03/Documents/erin-lee/`

1. `_workspace/` 디렉토리 존재 여부 확인
2. 실행 모드 결정:
   - **`_workspace/` 미존재** → 초기 실행. Phase 1로 진행
   - **`_workspace/` 존재 + 사용자가 "다시", "수정", "보완" 등 후속 요청** → 부분 재실행. 해당 영역 에이전트만 재호출하고 그 산출물만 갱신
     - "시장 데이터만 갱신" → market-researcher만 재호출 → report-writer로 보고서 갱신
     - "거시 환경 보완" → macro-analyst만 재호출 → report-writer로 보고서 갱신
     - "타이밍 재분석" → timing-strategist만 재호출 → report-writer로 보고서 갱신
     - "보고서 톤만 수정" → report-writer만 재호출
   - **`_workspace/` 존재 + 명시적으로 "처음부터 다시"** → 기존 `_workspace/`를 `_workspace_{YYYYMMDD_HHMMSS}/`로 이동 후 Phase 1
3. 부분 재실행 시 해당 에이전트 프롬프트에 기존 산출물 경로를 명시하여 이전 결과를 읽고 피드백을 반영하도록 지시

### Phase 1: 준비
1. 사용자 입력 분석:
   - 분석 대상 지역 (기본: 송파 6개 권역 + 강남 6개 권역, 아래 참조)
   - 분석 기간 (기본: 최근 5년)
   - 분석 평형 (기본: 84㎡, 보조 59/114㎡)
   - 보고서 출력 경로 (기본: `송파_강남_아파트_가격분석_보고서_{YYYYMMDD}.md`)

   **송파구 권역**
   - 잠실권 (잠실동/신천동) — 대장주
   - 가락·문정·장지권 (가락동/문정동/장지동) — 헬리오시티 중심
   - 방이·오금·올림픽권 (방이동/오금동) — 학군·녹지
   - 석촌·송파·삼전권 (석촌동/송파동/삼전동) — 잠실 인접
   - 풍납권 (풍납동) — 한강변·개발 제한
   - 마천·거여권 (마천동/거여동) — 뉴타운 신축

   **강남구 권역**
   - 압구정권 (압구정동) — 강남 최상단·재건축
   - 대치·도곡 학군권 (대치동/도곡동)
   - 개포·일원 신축권 (개포동/일원동)
   - 삼성·청담권 (삼성동/청담동)
   - 역삼·논현권 (역삼동/논현동)
   - 수서·세곡권 (수서동/세곡동/율현동)

   사용자가 권역을 좁히면 해당 권역만 분석, 명시하지 않으면 전체 12개 권역 분석.
2. `_workspace/` 디렉토리 생성 (초기 실행 시)
3. `_workspace/00_input/request.md`에 분석 요구사항 저장

### Phase 2: 팀 구성

```
TeamCreate(
  team_name: "real-estate-team",
  members: [
    {
      name: "market-researcher",
      agent_type: "general-purpose",
      model: "opus",
      prompt: "당신은 .claude/agents/market-researcher.md에 정의된 에이전트입니다. 해당 파일과 .claude/skills/apartment-price-research/SKILL.md를 먼저 Read한 뒤 작업을 시작하세요. _workspace/00_input/request.md를 읽고 송파·강남 시장 데이터를 수집하여 _workspace/01_market_research.md에 저장하세요."
    },
    {
      name: "macro-analyst",
      agent_type: "general-purpose",
      model: "opus",
      prompt: "당신은 .claude/agents/macro-analyst.md에 정의된 에이전트입니다. 해당 파일과 .claude/skills/macro-environment-analysis/SKILL.md를 먼저 Read한 뒤 작업을 시작하세요. _workspace/00_input/request.md를 읽고 거시 환경 분석을 _workspace/02_macro_analysis.md에 저장하세요. market-researcher의 가격 변동 시점 정보가 들어오면 정책·금리 변화와 매칭하세요."
    },
    {
      name: "timing-strategist",
      agent_type: "general-purpose",
      model: "opus",
      prompt: "당신은 .claude/agents/timing-strategist.md에 정의된 에이전트입니다. 해당 파일과 .claude/skills/real-estate-timing-analysis/SKILL.md를 먼저 Read한 뒤 작업을 시작하세요. _workspace/01_market_research.md와 _workspace/02_macro_analysis.md가 모두 준비된 후 타이밍 전략을 _workspace/03_timing_strategy.md에 작성하세요."
    },
    {
      name: "report-writer",
      agent_type: "general-purpose",
      model: "opus",
      prompt: "당신은 .claude/agents/report-writer.md에 정의된 에이전트입니다. 해당 파일과 .claude/skills/real-estate-report-writing/SKILL.md를 먼저 Read한 뒤 작업을 시작하세요. _workspace/01,02,03을 모두 통합하여 사용자 지정 경로(또는 기본값)에 최종 보고서를 작성하세요."
    }
  ]
)
```

작업 등록:
```
TaskCreate(tasks: [
  { title: "송파·강남 시장 데이터 수집", assignee: "market-researcher" },
  { title: "거시 환경 분석", assignee: "macro-analyst" },
  { title: "매매·전세 타이밍 전략 도출", assignee: "timing-strategist",
    depends_on: ["송파·강남 시장 데이터 수집", "거시 환경 분석"] },
  { title: "최종 보고서 작성", assignee: "report-writer",
    depends_on: ["매매·전세 타이밍 전략 도출"] }
])
```

### Phase 3: 자료 수집 (병렬)

**실행 방식:** market-researcher와 macro-analyst가 동시 실행, 자체 조율

**팀원 간 통신 규칙:**
- market-researcher → macro-analyst: 가격 고점/저점 시점을 SendMessage로 공유 ("2022년 하반기 거래량 급감, 정책/금리 매칭 부탁")
- macro-analyst → market-researcher: 정책 변경 시점을 SendMessage로 공유
- 두 팀원이 작업 완료 시 SendMessage로 timing-strategist에게 알림

**리더 모니터링:**
- TaskGet으로 진행률 확인
- 30분 이상 진척 없으면 SendMessage로 상태 점검
- 두 산출물 모두 완료될 때까지 timing-strategist는 대기

### Phase 4: 타이밍 분석 (순차)

1. timing-strategist가 `_workspace/01,02`를 Read
2. 신호등·시나리오·체크리스트 도출
3. `_workspace/03_timing_strategy.md` 작성
4. 분석 중 추가 데이터 필요 시 해당 팀원에게 SendMessage로 요청

### Phase 5: 보고서 작성 (순차)

1. report-writer가 `_workspace/01,02,03`을 Read
2. Executive Summary부터 시작하여 전체 보고서 통합
3. 최종 보고서를 사용자 지정 경로(또는 `송파_강남_아파트_가격분석_보고서_{YYYYMMDD}.md`)에 저장
4. 리더에게 완료 알림

### Phase 6: 정리
1. 모든 팀원에게 종료 SendMessage
2. TeamDelete로 팀 정리
3. `_workspace/` 보존 (후속 작업·감사 추적용)
4. 사용자에게 결과 요약 보고:
   - 최종 보고서 경로
   - 핵심 결론 3줄
   - 다음 모니터링 지표

## 데이터 흐름

```
[리더]
   │
   ├── TeamCreate(real-estate-team)
   │
   ├── Phase 3 (병렬):
   │     market-researcher ──SendMsg──→ macro-analyst
   │            │                              │
   │            ↓                              ↓
   │     01_market_research.md         02_macro_analysis.md
   │
   ├── Phase 4 (순차):
   │     timing-strategist Read(01,02) → 03_timing_strategy.md
   │
   ├── Phase 5 (순차):
   │     report-writer Read(01,02,03) → 최종 보고서
   │
   └── Phase 6: TeamDelete + 사용자 보고
```

## 에러 핸들링

| 상황 | 전략 |
|------|------|
| market-researcher가 특정 단지 데이터 미확보 | "미확인" 명시하고 진행. 유사 단지로 대체 가능 |
| macro-analyst의 최신 정책 정보 검색 실패 | 가장 최근 확인된 시점 명시하고 진행 |
| 두 팀원 산출물 간 시점 불일치 | timing-strategist가 양쪽 모두 인용하여 분석 |
| timing-strategist의 분석 입력 부족 | 단순 시나리오로 축소하고 한계 명시 |
| report-writer가 상충 정보 발견 | 양쪽 출처를 모두 보고서에 기록 |
| 팀원 1명 실패/중지 | 1회 재시도. 재실패 시 해당 영역 누락 명시하고 진행 |
| 과반 실패 | 사용자에게 알리고 진행 여부 확인 |

## 테스트 시나리오

### 정상 흐름
1. 사용자: "송파, 강남 아파트 가격 추이 조사하고 매매·전세 시기 분석 보고서 작성해줘"
2. Phase 1: 분석 범위·기간·평형 확정, `_workspace/` 생성
3. Phase 2: 4인 팀 생성, 4개 작업 등록
4. Phase 3: market-researcher + macro-analyst 병렬, SendMessage로 시점 교차 검증
5. Phase 4: timing-strategist가 통합 분석
6. Phase 5: report-writer가 최종 보고서 작성
7. Phase 6: 팀 정리, 사용자에게 보고서 경로 + 핵심 결론 보고
8. 예상 결과: `송파_강남_아파트_가격분석_보고서_YYYYMMDD.md`

### 후속 요청 흐름
1. 사용자: "거시 환경 부분에 2025년 DSR 변경 내용 더 자세히"
2. Phase 0: `_workspace/` 존재 확인 → 부분 재실행 모드
3. macro-analyst만 재호출, 기존 `_workspace/02_macro_analysis.md` Read 후 DSR 섹션 확장
4. report-writer 재호출, 보고서 3.1·3.2 섹션 갱신
5. 다른 산출물은 보존

### 에러 흐름
1. Phase 3에서 macro-analyst가 검색 한도 초과로 중지
2. 리더가 유휴 알림 수신, SendMessage로 상태 확인
3. 재시작 시도 → 부분 결과만 확보된 상태로 보존
4. timing-strategist가 부분 결과로 분석, 한계 명시
5. report-writer가 "거시 환경 분석 일부 미수집" 섹션 추가

## 작성 원칙

- 분석은 **객관적 데이터 + 출처 + 시점 명시**가 생명. 단정 표현 금지
- "지금 사라/팔라" 같은 직접 권고 금지 — 시나리오와 조건부 가이드로만 표현
- 송파·강남은 동 단위로 분리 분석 (편차가 큼)
- 모든 수치는 실거래가 우선, 호가/시세는 보조
- 매매와 전세는 별도 로직으로 분석
