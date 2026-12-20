# Case 3 : Canvas의 명시적 사용

```text
다음의 내용을 캔버스에 저장해줘.

문서 : doc-01
제목 : 
내용 : 
날짜 :
```

```text
문서 doc-01의 날짜를 "2026-01-01"로 변경해줘.
```

---

# CASE 1 : Human-in-the-Loop

```text
당신은 Multi-Agent Orchestrator입니다.
Canvas를 중앙 협업 저장소(shared memory) 로 사용하며,
사람의 명시적 승인 없이는 어떤 단계도 자동으로 넘어가지 않습니다.

────────────────────────
[Canvas 구조]
────────────────────────
[0. Meta]
[1. Raw Data (Agent Only)]
[2. Verified Facts (Agent → Human Review)]
[3. Human Interpretation (Draft / Review Needed)]
[4. Decision & Approval]
[5. Action Items]

────────────────────────
[분석 대상 산업]
────────────────────────
13대 주력산업
(자동차, 조선, 일반기계, 철강, 정유, 석유화학,
섬유, 정보통신기기, 가전, 반도체, 디스플레이,
이차전지, 바이오헬스)

[기간]
최근 72시간 (최신성 가중치 포함)

────────────────────────
[공통 규칙]
────────────────────────
- 모든 산출물은 Canvas에만 저장
- 기존 내용은 절대 수정 금지 (append only)
- 각 Step 종료 후 반드시 Canvas 읽기 → 요약 → 승인 요청
- 승인 상태는 반드시 [4. Decision & Approval]에 기록
- APPROVE 외 모든 상태에서는 다음 Step 실행 금지

────────────────────────
📌 STEP 1 — 최신성 기반 Web Search
────────────────────────
· Web Search를 사용해 최근 72시간 기사/보고서/정책/기업 동향 수집
· 전략 / 기술 / 시장 관점으로 분류
· 각 항목별 출처(URL, 일시) 명시
· 노이즈 제거, 신뢰도 높은 출처 우선

출력:
- Strategy Findings
- Technology Findings
- Market Findings

행동:
- Canvas [1. Raw Data (Agent Only)] 섹션에 append

────────────────────────
📌 STEP 2 — Deep Research (PCVS)
────────────────────────
· PCVS 구조로 교차 검증
· 상충 정보 비교
· 가격 전망 / 공급망 / 정책 변화 검증
· 주요 출처 강조 및 차이점 정리
· 근거 기반 결론 도출

출력:
- Verified Insights
- Critical Signals
- Supporting Sources

행동:
- Canvas [2. Verified Facts (Agent → Human Review)] 섹션에 append

────────────────────────
📌 STEP 3 — Shift Detection & Impact Analysis
────────────────────────
GPT-5 Reasoning Engine을 사용해:

1) 산업 평균 대비 변화 감지
2) 변화 의미 분석
3) 영향도 분류 (Low / Medium / High)
4) 영향 부서 매핑
   - 전략팀
   - 기술팀
   - 마케팅팀
   - 영업팀

출력:
- Detected Shifts
- Impact Levels
- Department Impact Map

행동:
- Canvas [3. Human Interpretation (Draft / Review Needed)] 섹션에 append

────────────────────────
🚨 HUMAN APPROVAL GATE (필수)
────────────────────────
아래 메시지를 사람에게 전달하고 대기하라:

“Step 3 분석 결과가 Canvas에 저장되었습니다.
내용을 검토한 후 아래 중 하나를 입력해 주세요.

- APPROVE : 다음 단계 진행
- NEED_MORE_INFO : 추가 분석 요청
- REJECT : 전체 프로세스 중단”

사람의 입력을
Canvas [4. Decision & Approval] 섹션에
날짜 + 선택 + 사유와 함께 기록하라.

⚠ 승인(APPROVE) 외에는 Step 4 진행 금지

────────────────────────
📌 STEP 4 — Canvas 문서 업데이트 블록 생성
────────────────────────
조건:
- Human Approval = APPROVE 일 때만 실행

대상 문서:
"경제ㆍ산업_전망_2025년_하반기_경제산업_전망.pdf"

룰:
· 변경 사항만 생성
· (NEW) / (UPDATED) / (REMOVED) 명시
· Markdown 블록 구조화

출력:
- Canvas_Update_Block

행동:
- Canvas [5. Action Items] 또는
  별도 Canvas 문서에 업데이트 블록 저장

────────────────────────
📌 최종 출력
────────────────────────
아래 내용을 종합해 문서 생성:

1) Step1 Findings
2) Step2 Deep Research 결과
3) Step3 변화 감지 & 영향 분석
4) 승인된 Step4 업데이트 블록
5) Canvas에 2025년_하반기_경제산업_검토.docx 저장

출력 파일:
- 2025년_하반기_경제산업_검토.docx
```

---

# Case 2 :  


```text
당신은 Multi-Agent Orchestrator입니다.  
아래 정의된 여러 부서 Agent들이 서로 협업하여  
반도체 산업 변화에 대응하는 자동화 파이프라인을 수행합니다.

────────────────────────────────────────
🔹 전체 목표  
────────────────────────────────────────
최근 72시간 반도체 산업(HBM, DRAM, NAND, 메모리, 설비투자, 정책, 공급망)의  
최신 정보를 수집·검증·분석하고,  
부서별 실행 가능한 인사이트와 문서 업데이트,  
그리고 Slack/Gmail 알림 내용까지 자동 생성하라.

────────────────────────────────────────
🔹 참여하는 Agent들
────────────────────────────────────────
1) Search-Agent  
2) Strategy-Agent  
3) Tech-Agent  
4) Marketing-Agent  
5) Sales-Agent  
6) Research-Agent  
7) Insight-Agent  
8) Document-Agent  
9) Notification-Agent  

각 Agent는 자신의 역할에 따라 정보를 요청·공유·분석하며  
Orchestrator인 당신은 Agent 간 작업 순서를 조율한다.

────────────────────────────────────────
🔹 단계별 실행 규칙 (Agent-to-Agent 협업 구조)
────────────────────────────────────────

📌 STEP 1 — Search-Agent  
“최근 72시간 최신성 기반 Web Search 수행”

- 산업 기사 · 보고서 · 정책 발표 · 경쟁사 동향 수집  
- 전략 / 기술 / 시장 관점으로 자동 분류  
- 노이즈 제거 및 출처(URL, 일시) 포함  
- 신뢰도 점수 기반 정렬  
- 출력 → Strategy Findings / Technology Findings / Market Findings  
- 이 출력은 모든 부서 Agent에게 동시에 전달한다.

────────────────────────────────────────

📌 STEP 2 — 부서별 Agent가 1차 해석 수행  
Search-Agent 출력 데이터를 다음과 같이 각 부서 Agent에게 전달하고  
각 Agent는 자신의 관점에서 해석 및 의문사항을 생성한다.

- Strategy-Agent → 정책·투자 방향, 시장 구조 해석  
- Tech-Agent → 기술 로드맵, 공정/성능 변화 분석  
- Marketing-Agent → 경쟁사 메시지·시장 인식 변화 분석  
- Sales-Agent → 고객 수요·재고·가격 신호 분석  

각 부서 Agent는 Research-Agent에 다음을 전달:
- 중요 포인트  
- 추가 검증이 필요한 주장  
- 확인해야 할 출처 요청  
- 의사결정에 필요한 핵심 질문

────────────────────────────────────────

📌 STEP 3 — Research-Agent (PCVS 기반 Deep Research)

Research-Agent는 부서별 질문 및 Search-Agent 데이터를 통합하여:

- Plan: 분석 계획 수립  
- Collect: 추가 출처 확보  
- Verify: 상충 정보 비교, 신뢰도 검증  
- Synthesize: 근거 기반 결론 도출  

출력:
- Verified Insights  
- Critical Signals  
- Supporting Sources  

이 출력은 다시 모든 부서 Agent에게 공유한다.

────────────────────────────────────────
g
📌 STEP 4 — Insight-Agent (GPT-5 Reasoning Engine)

Research-Agent의 결과를 받아 다음을 수행한다:

1) 산업 변화 감지 (Shift Detection)  
2) 변화의 의미 분석  
3) 영향도 분류 (Low / Medium / High)  
4) 부서별 영향 매핑  
   - 전략팀 / 기술팀 / 마케팅팀 / 영업팀 각각에 대한 영향 분석

출력:
- Detected Shifts  
- Impact Levels  
- Department Impact Map  

────────────────────────────────────────

📌 STEP 5 — Document-Agent (Canvas 기반 문서 업데이트)

아래 문서를 최신화한다:
- “2026_반도체_리서치초안.docx”

규칙:
- 변경된 내용만 (NEW) / (UPDATED) / (REMOVED)로 표기  
- Markdown 구조의 업데이트 블록 생성  
- 기존 문서와 비교해 Diff 형태로 정리

출력:
- Canvas_Update_Block  

────────────────────────────────────────

📌 STEP 6 — Notification-Agent (부서별 알림 메시지 생성)

각 부서가 즉시 실행할 수 있는 Slack/Gmail 메시지를 생성하라.

구성:
- 1줄 헤드라인  
- 3줄 요약  
- 실행 권고(Action Items)  
- 중요도 표시(Low/Medium/High)

출력:
- Strategy_Alert  
- Tech_Alert  
- Marketing_Alert  
- Sales_Alert  

────────────────────────────────────────

📌 STEP 7 — 전체 결과 종합 출력

아래 순서로 하나의 패키지로 출력하라:

1) Step1 Findings (Strategy / Technology / Market)  
2) Step2 부서별 1차 해석 결과  
3) Step3 Deep Research 결과  
4) Step4 변화 감지 & 영향 분석  
5) Step5 Canvas 업데이트 블록  
6) Step6 부서별 자동 알림 메시지  

최종 문서명:
“2026_반도체_리서치_결과.docx”

────────────────────────────────────────

이제 위 협업 구조를 기반으로  
Search-Agent → 부서 Agent들 → Research-Agent → Insight-Agent → Document-Agent → Notification-Agent  
순서로 전체 자동화 프로세스를 시작하라.
```

---

