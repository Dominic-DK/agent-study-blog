# `Dominic-DK/critic-loop` 5분 체험 가이드 (W5 공통)

> **저장소**: https://github.com/Dominic-DK/critic-loop
> **핵심 원리**: LLM에게 말로만 「잘 검토해 줘」라고 부탁하지 않고, **실행 전에 평가 기준과 합격선을 코드로 봉인**한 뒤 종료 코드(exit code)로 통과·거부를 판정하는 도구입니다.

---

## ⚠️ 20달러 플랜 사용량 안내 (필독)

| 도구 · 단계 | 모델 호출 | 비용 | 스터디 W5 권장 |
|---|---:|---|---|
| `critic-loop --tiers 1` (결정론적 스캔) | 0회 | **없음** | ✅ **필수 체험** |
| `reference-bench` (`bench-init.sh` · `bench-log.sh`) | 0회 (로컬 집계) | **없음** | ✅ **필수 체험** |
| `critic-loop --tiers 1,2` (단발 검토) | 경량 모델 | 낮음 | 선택 |
| `critic-loop --tiers 1,3,A` (장기 적대 루프) | 프런티어 2종 다회 | **매우 높음** | ⛔ W5 범위 제외 (20달러 한도 주의) |

---

## 1. 설치 및 한국어 전환 (2분)

```bash
git clone https://github.com/Dominic-DK/critic-loop.git
cd critic-loop
python3 scripts/setup.py
python3 scripts/set_language.py ko
```

다른 프로젝트에서도 Claude Code 스킬로 불러 쓰려면 사용자 스킬 폴더로 복사합니다.

```bash
mkdir -p ~/.claude/skills
cp -r .claude/skills/critic_loop_research ~/.claude/skills/
cp -r .claude/skills/reference-bench ~/.claude/skills/
```

---

## 2. 모델 비용 0원 · Tier 1 결정론적 스캔 실행

고립 참조(깨진 링크), 중복 ID, 선언과 구현 불일치, 빈 필드를 모델 호출 없이 코드만으로 찾아냅니다.

```bash
C=/path/to/critic-loop/.claude/skills/critic_loop_research/scripts

# 1) 실행 기준 초기화 (같은 폴더 재초기화 불가 — 기준 봉인)
$C/critic-init.sh .critic/w5-scan D1,D2 0 0 0 --tiers 1

# 2) 내 프로젝트 폴더를 대상으로 Tier 1 스캔 실행
$C/critic-run.sh .critic/w5-scan --target /path/to/my-project
```

- 종료 코드 **`1` = 결함 발견**, **`0` = 결함 없음**
- 결과 파일: `.critic/w5-scan/ledger/t1-scan.json`

---

## 3. 합격선 봉인 · `reference-bench` 채점 루프 실행

실행 전에 항목별 최소 점수와 합계 합격선을 잠그고, 라운드마다 **근거 인용 한 줄**을 적어야만 점수를 기록할 수 있습니다.

```bash
B=/path/to/critic-loop/.claude/skills/reference-bench/scripts

# 1) 합격선 봉인: bench-init.sh <실행폴더> <항목CSV> <항목최소점수> <합계기준>
$B/bench-init.sh .bench/w5-eval A1,A2,A3 3 10

# 2) 라운드 기록 (1회차 실행 시 anchors/R0.md 템플릿 생성 후 종료 코드 2로 멈춤)
$B/bench-log.sh .bench/w5-eval R0 - 2,3,3 "초기 기준선"

# 3) 생성된 .bench/w5-eval/anchors/R0.md 에 항목별 근거 인용 한 줄씩 작성

# 4) 같은 명령 재실행 → 종료 코드 0=KEEP(유지), 1=REVERT(되돌림)
$B/bench-log.sh .bench/w5-eval R0 - 2,3,3 "초기 기준선"
```

> **주의**: 근거 인용이 비어 있으면 `bench-log.sh`가 점수 기록 자체를 거부합니다. 기준을 바꿀 때는 기존 폴더를 덮어쓰지 않고 새 실행 폴더를 만듭니다.
