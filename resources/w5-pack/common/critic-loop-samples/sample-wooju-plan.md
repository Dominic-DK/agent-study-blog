# 우주 위키 · 기획 1장용 `critic-loop` · `reference-bench` 활용 샘플 데이터

> ① `critic-loop --tiers 1`(비용 0원)으로 내 위키 폴더의 깨진 링크·빈 필드를 검사하고,
> ② `reference-bench`로 **레퍼런스 3개에서 도출한 기준**에 맞춰 「다가온 트렌드 살리기」 기획 1장을 채점·개선하는 샘플입니다.

## 1. 위키 폴더 Tier 1 스캔 (모델 비용 0원)

```bash
C=/path/to/critic-loop/.claude/skills/critic_loop_research/scripts
$C/critic-init.sh .critic/wiki-check D1,D2 0 0 0 --tiers 1
$C/critic-run.sh  .critic/wiki-check --target /path/to/trend-agent
```

- 실행 결과 `.critic/wiki-check/ledger/t1-scan.json`에서 깨진 위키 링크(고립 참조), 중복 항목, 비어 있는 필드를 확인합니다.
- 실전 2에서 직접 만드는 `scripts/wiki_stats.py` 결과와 나란히 비교해 보면 결정론적 검사가 무엇을 잡는지 한눈에 이해할 수 있습니다.

---

## 2. 기획 1장 채점용 레퍼런스 3개 & 합격선 봉인

기획 초안을 쓰기 전에, 평소에 **「이 기획서·보고서는 잘 썼다」고 느끼는 레퍼런스 3개**를 고르고 공통 기준 3가지를 도출합니다.

- `R-A`: 대학내일 캐릿 트렌드 브리핑 1편 (초반 3줄에 구체적 수치와 출처 제시)
- `R-B`: 오픈서베이 보고서 요약 1편 (대중 반응 데이터와 해석을 구분해 서술)
- `R-C`: 인상 깊었던 브랜드 팝업 기획 사례 1편 (관찰 → 실행 아이디어 3단계 연결)

**평가 항목 (5점 척도) & 합격선 봉인**:
- `A1` 근거와 출처 (날짜·출처 링크 3건 이상, 사실과 가설 분리)
- `A2` 취향 분리와 대중 맥락 (내 취향 거리 명시, 「왜 남들이 반응하는가」 서술)
- `A3` 실행 구체성과 반론 (실행 3단계 + 예상 리스크 포함)

**합격선 선언**: 모든 항목 **3점 이상**, 총합 **11점 이상** (15점 만점)

```bash
B=/path/to/critic-loop/.claude/skills/reference-bench/scripts
$B/bench-init.sh .bench/plan-w5 A1,A2,A3 3 11
```

---

## 3. 라운드 R0 (AI 초안 직후) 샘플 데이터

### 실행 명령
```bash
$B/bench-log.sh .bench/plan-w5 R0 - 3,2,2 "초안: AI가 작성한 기획 1장 (사람 수정 전)"
```

### `.bench/plan-w5/anchors/R0.md` 샘플
```markdown
A1: 출처 링크 3건 포함됐으나 1건에 날짜 누락 — plan-draft.md:14 (R-A 기준: 수치·사례마다 시점 표기)
A2: 「MZ세대가 열광한다」 같은 일반론만 있고 내 취향 거리·대중 공유 이유 부재 — plan-draft.md:22 (R-B 기준: 반응 데이터와 해석 분리)
A3: 실행 아이디어가 「SNS 바이럴 유도」처럼 추상적이고 반론 없음 — plan-draft.md:31 (R-C 기준: 구체적 3단계 실행)
```

- 총합 `7/15` (`A2`·`A3`가 기준 3 미만) → 바로 **「아님」 3곳 표시** 대상으로 확정!

---

## 4. 라운드 R1 (내가 「아님」 3곳 수정한 최종본) 샘플 데이터

### 실행 명령
```bash
$B/bench-log.sh .bench/plan-w5 R1 A1,A2,A3 4,4,4 "수정본: 날짜 보완 + 취향 거리/공유 이유 분리 + 실행 3단계·반론 추가"
```

### `.bench/plan-w5/anchors/R1.md` 샘플
```markdown
A1: 출처 4건 모두 날짜·링크 표기, 사실과 내 가설을 문단으로 분리 — plan-final.md:12-20
A2: 취향 거리 「멈」 명시, 밈 전체가 아니라 캐릭터별 스토리 소비 포인트로 대중 반응 분석 — plan-final.md:24-29
A3: 실행 3단계(소재 선별 → 숏폼 2종 테스트 → 댓글 반응 측정)와 과소비 피로감 반론 추가 — plan-final.md:33-46
```

- 판정 결과: 총합 `7 → 12`, 모든 항목 `4 ≥ 3` → 종료 코드 **`0 (KEEP)` · 합격선 통과!**
