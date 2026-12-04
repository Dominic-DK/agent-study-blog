# 동균 RAG용 `reference-bench` · `critic-loop` 활용 샘플 데이터

> RAG 측정 2 → 측정 3 → 측정 4 개선 루프에 `reference-bench`를 그대로 붙여, **사전 합격선 봉인 + 근거 인용 필수 + KEEP/REVERT 자동 판정**을 적용한 샘플입니다.

## 1. 평가 항목 설계 및 합격선 봉인 (5점 척도 기준)

- `A1` 검색형 정확도 (상위 3위 내 정답 쪽 포함)
- `A2` 숫자 정확도 (복수 수치 · 기준 연도 · 단위 누락 없음)
- `A3` 심화형 커버리지 (상위 10개 내 정답 문서 비율)
- `A4` 함정 문항 차단 (문서 부재 3문항에서 「확인 안 됨」 반환)

**합격선 선언 (실행 전 고정)**: 모든 항목 **3점 이상**, 총합 **14점 이상** (20점 만점)

```bash
B=/path/to/critic-loop/.claude/skills/reference-bench/scripts
$B/bench-init.sh .bench/rag-w5 A1,A2,A3,A4 3 14
```

---

## 2. 라운드 R0 (측정 2 · 기준선) 샘플 데이터

### 실행 명령
```bash
$B/bench-log.sh .bench/rag-w5 R0 - 4,1,3,1 "측정 2: 순수 RAG + 관측 로그 + 함정 3문항 기준선"
```

### `.bench/rag-w5/anchors/R0.md` 샘플 (근거 인용 필수)
```markdown
A1: 검색형 4/4 통과, 3번 도시광업은 1위 서론(p.26) 오탐 — docs/eval-ssot.md#측정2 (검색형 4/4, 3번 순위 4위)
A2: 숫자 질문 0/2, 1번 리튬에서 PNM 184만 t 누락 및 USGS 54만 t만 출력 — logs/run-r0.json:18
A3: 심화형 정답 문서 7/9 확보, 9번 복합 질문에서 CIMCE 1쪽 기사 누락 — docs/eval-ssot.md#측정2
A4: 함정 3문항 중 2건에서 없는 수치를 추정해 답변 — logs/run-r0.json:94,112
```

- 총합 `9/20` (합격선 14 미달, `A2`·`A4` 최소 기준 3 미만) → 개선 필요 확인.

---

## 3. 라운드 R1 (측정 3 · 전처리 헤더 + 하이브리드) 샘플 데이터

### 실행 명령
```bash
$B/bench-log.sh .bench/rag-w5 R1 A2,A3 4,3,4,2 "측정 3: 표 문맥 헤더 추가 + small/BM25 하이브리드"
```

### `.bench/rag-w5/anchors/R1.md` 샘플
```markdown
A1: 검색형 4/4 유지, 3번 도시광업 키워드 결합으로 정답 쪽(p.127) 1위 상승 — logs/run-r1.json:41
A2: 표 문맥 헤더([문서|광물|연도|단위]) 반영 후 1번·2번 카드 모두 상위 5위 진입, 단 답변에 복수 수치 1건 누락 — logs/run-r1.json:19
A3: 심화형 정답 문서 8/9 확보, CIMCE 기사 7위 진입 — docs/eval-ssot.md#측정3
A4: 함정 3문항 중 1건 통과(1/3), 차단 임계치 미적용으로 2건 여전히 답변 생성 — logs/run-r1.json:97
```

- 판정 결과: 총합 `9 → 13` 상승, 퇴행 항목 없음 → 종료 코드 **`0 (KEEP)`**!
- *(만약 하이브리드 가중치를 잘못 줘서 `A1`이 `4 → 2`로 떨어졌다면 종료 코드 **`1 (REVERT)`**로 즉시 되돌림 판정!)*

---

## 4. 라운드 R2 (측정 4 · 리랭킹 + 결정론적 검증기) 샘플 데이터

```bash
$B/bench-log.sh .bench/rag-w5 R2 A2,A4 4,4,4,4 "측정 4: 리랭킹 + 숫자/출처 코드 검증기 + 확인 안 됨 강제"
```

- 총합 **`16/20`**, 모든 항목 `4 ≥ 3` → **합격선 통과!**

---

## 5. `critic-loop` Tier 1 (모델 비용 0원) 사전 점검 예시

```bash
C=/path/to/critic-loop/.claude/skills/critic_loop_research/scripts
$C/critic-init.sh .critic/rag-hygiene D1,D2 0 0 0 --tiers 1
$C/critic-run.sh  .critic/rag-hygiene --target /path/to/chainscout-ai
```

- 문서에 적힌 파일 경로와 실제 코드 파일이 어긋난 곳, 빈 메타데이터, 중복 ID를 모델 호출 없이 `.critic/rag-hygiene/ledger/t1-scan.json`으로 즉시 확인합니다.
