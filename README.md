# 송파 · 강남 아파트 가격 추이 및 매매 · 전세 타이밍 보고서

> 2026년 5월 기준 송파 6 · 강남 6 권역의 가격 사이클, 거시 환경, 매매·전세 타이밍을 정리한 의사결정 보조 자료. Claude Code 4인 에이전트 팀이 협업하여 제작.

## 🔗 Live

**https://okd-01.github.io/songpa-gangnam-2026/**

인터랙티브 웹사이트. 12개 권역 신호등, 5년 가격 차트, 3 시나리오 토글, 매수 체크리스트.

## 📋 보고서 개요

| 항목 | 내용 |
|------|------|
| **분석 기간** | 2021-05 ~ 2026-05 (5년) |
| **대상 권역** | 송파 6 + 강남 6 = 12개 |
| **주력 평형** | 전용 84㎡ (보조 59/114㎡) |
| **작성일** | 2026-05-13 (양도세 종료 D-4) |

**송파 6권역:** 잠실 · 가락·문정·장지 · 방이·오금·올림픽 · 석촌·송파·삼전 · 풍납 · 마천·거여
**강남 6권역:** 압구정 · 대치·도곡 · 개포·일원 · 삼성·청담 · 역삼·논현 · 수서·세곡

## 🔑 핵심 결론

1. **시장 사이클** — 2021 정점 → 2022~23 -25~30% → 2024 V자 → 2025 신고가 → 2026 Q1 단기 조정 **-17.4%** (강남 3구 1→3월)
2. **매매 신호** — 12개 권역 대부분 🔴→🟡 또는 🟡. 압구정 🔴 / 대치·잠실 🔴→🟡 / 외곽 🟢→🟡
3. **전세 신호** — 잠실권 🟢 (르엘 + 래미안 아이파크 **4,543세대** 입주), 강남 학군권 🔴→🟡 (시즌 부담)

## 📊 핵심 변곡점 5선

- **2026-05-09** 양도세 중과 유예 종료 D-day
- **2026-05-21** 대치 은마 사업시행인가 신청 총회
- **2026-05-23** 압구정 4구역 시공사 선정 총회
- **2026 Q4** BOK 추가 인하 가능성 (현재 2.50% 7회 동결)
- **2026-12-31** 토지거래허가구역 한시 지정 만료

## 🗂 저장소 구조

```
.
├── docs/                                       # GitHub Pages 배포 폴더
│   └── index.html                              # 인터랙티브 웹사이트
├── _workspace/                                 # 분석 산출물 (소스)
│   ├── 00_input/request.md                     # 분석 요청 명세
│   ├── 01_market_research.md                   # 시장 데이터 수집 (31KB · 425줄)
│   ├── 02_macro_analysis.md                    # 거시 환경 분석 (23KB · 306줄)
│   ├── 03_timing_strategy.md                   # 매매·전세 타이밍 (33KB · 483줄)
│   ├── 송파_강남_아파트_가격분석_보고서_20260513.md   # 최종 보고서 (70KB · 965줄)
│   └── web/index.html                          # 웹사이트 원본
├── .claude/                                    # Claude Code 하네스
│   ├── agents/                                 # 4인 에이전트 정의
│   │   ├── market-researcher.md
│   │   ├── macro-analyst.md
│   │   ├── timing-strategist.md
│   │   └── report-writer.md
│   └── skills/                                 # 5개 스킬
│       ├── real-estate-orchestrator/
│       ├── apartment-price-research/
│       ├── macro-environment-analysis/
│       ├── real-estate-timing-analysis/
│       └── real-estate-report-writing/
└── CLAUDE.md                                   # 프로젝트 가이드
```

## 🤖 제작 — 4인 에이전트 팀

`/real-estate-orchestrator` 스킬이 4단계 워크플로우로 협업.

| Phase | 에이전트 | 역할 | 산출물 |
|-------|---------|------|--------|
| 3a | market-researcher | 송파·강남 실거래가/시세/거래량 수집 | `01_market_research.md` |
| 3b | macro-analyst | 금리/정책/대출규제/입주물량 분석 | `02_macro_analysis.md` |
| 4 | timing-strategist | 매매·전세 타이밍 신호 도출 | `03_timing_strategy.md` |
| 5 | report-writer | 통합 보고서 작성 | 최종 보고서 |

Phase 3a/3b는 병렬, SendMessage로 변곡점 ↔ 거시 환경 교차 검증. Phase 4/5는 순차.

## 🎨 웹사이트 — 디자인 스택

- **컨셉:** Editorial Luxury × Data Sophistication (금융 매거진 + 럭셔리 부동산 카탈로그)
- **타이포:** Fraunces (Variable Serif) + Pretendard Variable + Cormorant Garamond
- **컬러:** Midnight Navy `#06071A` + Champagne Gold `#C9A961` + Terracotta/Mustard/Sage 시그널
- **배경:** 4-layer animated (gradient mesh + 한강 SVG flow + 60 stars + grain noise + cursor spotlight)
- **인터랙티브:** 신호등 카드 expand, 시나리오 SVG morph, 가격 차트 hover tooltip, 라이브 체크리스트

단일 HTML 파일 (83KB, 외부 의존성: Google Fonts + Pretendard CDN).

## ⚠️ 면책

본 자료는 공개된 실거래 데이터, 한국은행 · 금융위 · 국토부 등 공신력 출처, 언론 보도 및 시장 통계를 종합한 **시나리오 기반 의사결정 보조자료**입니다.

- 어떤 단지·시점에 대한 매수·매도·갱신을 직접 권고하지 않습니다.
- 표기된 신호등(🟢🟡🔴)은 "절대 추천"이 아니라 "현 시점 정량·정성 요인의 압력 방향"을 의미합니다.
- 모든 실거래 결정은 본인의 자금·세금·생애주기·세무·금융 상담을 거쳐 결정해야 합니다.

## 📝 라이선스

분석 콘텐츠는 개인 의사결정 보조 목적. 무단 재배포 금지.
