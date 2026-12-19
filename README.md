<!--
분류: 공개 README (foothold-go2 · 조직 얼굴 저장소)
작성: Claude 작업자 (오흥재 지시, task_5ca367ec6f20) · 2026-12-19 21:2x (팀장 21:10 검토 반영 2 판)
근거: 최종 발표 덱 (12/10) 쪽과 노트 · foothold-lab 계보 6 · 8 문서 · v2 종합보고서 (09/28) · ckpt-check-0423 (12/08) · LAB-ANSWER-1815 (12/05) · release/policies 조건표 · 팀장 실기 관찰 (12/19 전달)
요지: Isaac Lab 에서 학습한 보행 정책 (START m20500 · AME-2 m30001) 을 ONNX 계약으로 묶어 실기 Go2 X 의 Jetson 에 올린 과정과 판단, 그리고 못 한 것
상태: 2 판 · PR #18
-->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/foothold-project/foothold-brand/main/assets/logo/v1/foothold-lockup-primary-dark.svg">
    <img src="https://raw.githubusercontent.com/foothold-project/foothold-brand/main/assets/logo/v1/foothold-lockup-primary-light.svg" width="320" alt="FOOTHOLD">
  </picture>
</p>

<h2 align="center">시뮬에서 배운 험지 보행을 실기 Go2 X 에 올리다</h2>

<p align="center">Reinforcement-learned terrain locomotion on a real Unitree Go2 X, from Isaac Lab training to an ONNX policy contract on the onboard Jetson.</p>

<p align="center">
  <a href="https://app.foothold-project.dev"><img src="https://img.shields.io/badge/live%20app-app.foothold--project.dev-0e7a6e" alt="Live app"></a>
  <a href="https://foothold-project.vercel.app"><img src="https://img.shields.io/badge/research%20log-foothold--project.vercel.app-161c26" alt="Research log"></a>
  <a href="https://foothold-project.vercel.app/deliverables.html"><img src="https://img.shields.io/badge/deliverables-final%20deck%20%C2%B7%20reports-4a5566" alt="Deliverables"></a>
  <img src="https://img.shields.io/badge/robot-Unitree%20Go2%20X-4a5566" alt="Robot">
  <img src="https://img.shields.io/badge/sim-Isaac%20Lab%20v2.3.2-76b900" alt="Isaac Lab">
</p>

<p align="center">
  <img src="docs/media/hero3.gif" width="720" alt="왼쪽부터: 처음 Jetson 에 올렸을 때 관절이 튀는 실기 Go2 X, 실행 박자를 고친 뒤 같은 정책으로 걷는 실기, 실기 관절 기록을 시뮬에서 재현한 장면">
</p>
<p align="center"><sub>처음 올렸을 때 제어 지연으로 관절이 튐 · 실행 박자를 고친 뒤 같은 START 정책으로 걸음 · 같은 실기 관절 기록을 시뮬에서 재현</sub></p>

&nbsp;

Go2 에게 사람이 주는 명령은 앞뒤 속도 · 옆 속도 · 회전, 세 개뿐입니다. 이 명령을 열두 관절의 목표 각으로 바꾸는 보행 정책을 Isaac Lab 에서 강화학습으로 만들었고, ONNX 와 계약 파일로 묶어 Go2 X 안의 Jetson Orin NX 에서 돌렸습니다. 이 저장소는 그 계약과 정책 묶음, 시뮬과 실기를 맞대 본 방법을 담고 있습니다.

인공지능사관학교 7 기 실증 02 팀 FOOTHOLD 의 결과물이며, 2026-12-10 최종 발표에서 정보통신산업진흥원장상 (우수상) 을 받았습니다.

| 정책 | 정본 | 시뮬 성적 | 실기 |
|---|---|---|---|
| **START** · 명령대로 걷기 | **m20500** (원본 이름 Gamp3s2 m250 raw · 누적 20,900 회) | 기본 명령 13 가지 × 지도 셋에서 64 대 중 가장 나쁜 경우에도 63 대가 끝까지 섬 | Go2 X 에서 보행 검증 |
| **AME-2** · 지형을 보고 넘기 | **m30001** (teacher · 누적 30,001 회) | 12 가지 지형 × 10 단계, 48,000 에피소드에서 목표 도달 90.00 % | 실기에서는 걷지 않음. 시뮬 검증과 앱 서버 시뮬 로봇에 씀 |

## START 를 어떻게 바꿨나

<p align="center">
  <img src="docs/media/start-commands-first.png" width="640" alt="평지에서 기본 명령을 먼저 익히고, 지도를 거쳐 험지로 넘어가는 학습 순서 그림">
</p>

원래 START 논문은 지형 학습을 전진 명령으로만 합니다. 현장에서는 사람이 조이스틱이나 앱으로 로봇을 몰기 때문에, 어느 지형에서든 옆으로 가고 돌고 뒤로 물러설 수 있어야 했습니다. 그래서 학습 순서를 바꿨습니다.

| | START 논문 | FOOTHOLD |
|---|---|---|
| 지형 위 명령 | 전진 | 앞뒤 · 옆 · 회전 조합 기본 명령 13 가지 |
| 학습 순서 | 지형 학습 | 평지에서 기본 명령을 먼저 쌓고 (EX-40 · 41 · 42 기본 보행), 그 위에 지형 단계 |
| 지도 | 깊이로 복원한 높이 지도 | 정답 지도 · 복원 지도 (pred) · 지도 끔 세 가지에서 모두 걷게 평가. 실기 ONNX 도 map_on · map_off 둘 |

깊이 영상에서 높이 지도를 복원하고, 암묵 추정기로 몸 상태를 추정해 actor 가 관절 목표를 내는 구조는 START 를 따랐습니다.

## 시뮬과 실기를 맞대다

2026-11-23 실기 관절 기록을 시뮬에서 그대로 재생해 일곱 구간을 대조했습니다. 그중 네 쌍입니다.

| 걸음 통계 | 실기 | 시뮬 |
|---|---|---|
| 엉덩이 좌우 흔들림 · 빠른 걸음 | 0.317 rad | 0.285 rad |
| 엉덩이 좌우 흔들림 · 대각 | 0.589 rad | 0.575 rad |
| 발 들기 · 빠른 걸음 | 0.083 m | 0.076 m |
| 계단 오르기 · 몸 굴림 | 6.3° | 6.2° |

정책 쪽에서는 PyTorch 와 onnxruntime CPU 출력 차이를 시험 벡터로 잽니다 (앞 저장본 묶음 start-m15500 에서 최대 7.48e-6, 기준 1e-4). 브라우저 시뮬 · 서버 시뮬 · Jetson 의 START 정책 파일은 sha256 이 모두 같습니다.

<p align="center">
  <img src="docs/media/system.jpg" width="820" alt="웹 · 폰 앱에서 앱 서버를 거쳐 로봇 안 Jetson 의 에이전트 · 모드 관리자 · 저수준 실행기로, 그리고 Go2 몸의 모터와 센서로 이어지는 시스템 그림">
</p>
<p align="center"><sub>사람 (웹 · 폰) → 앱 서버 → 로봇 안 Jetson (에이전트 · 모드 관리자 · 저수준 실행기) → Go2 몸. 걸음 계산은 로봇 안에서만 돕니다.</sub></p>

## 기술 여정

결정마다 문제 · 판단 · 결과 · 의미 순서로 적었습니다.

**1. 출발점은 NVIDIA rsl_rl 정책이었다.**
- 문제: Isaac Lab 이 주는 Go2 rough 정책은 학습에 없던 여덟 지형에서 43.9 % 만 통과했다.
- 판단: MVP 에서는 rsl_rl PPO 틀을 그대로 두고 보상 · 명령 범위 · 학습 지형만 바꿨다.
- 결과: v2 가 같은 여덟 지형에서 88.5 % 를 냈지만 징검돌은 8.0 % 였다.
- 의미: 몸 감각만으로는 디딜 곳을 고를 수 없어서, 높이 지도를 관측에 넣는 START 구조로 옮겼다 ([v2 종합보고서](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20260928-v2-mvp-report.md)).

**2. 기본 명령을 먼저, 지형은 그다음.**
- 문제: 지형부터 배우면 지형 위에서 옆걸음 · 회전 · 후진을 몰 수 없다.
- 판단: 부모 저장본 없이 m0 부터 기본 명령 보행을 쌓고 (EX-40), 복원 지도로 이어 배운 뒤 (EX-42 기본 보행) 지형 단계로 넘겼다.
- 결과: 지형 직전의 앞 저장본 m15500 이 평탄 · 연속 지형에서 13 가지 명령을 지도 셋 모두로 따랐다.
- 의미: 그 위에 지형을 얹은 정본 m20500 도 13 명령 × 지도 셋 시험에서 64 대 중 최소 63 대가 끝까지 섰다.

**3. AME-2 를 네 발로 다시 풀었다.**
- 문제: AME-2 는 두 발 보행 논문이라 다리 수와 디딤 방식이 Go2 와 다르다.
- 판단: teacher 는 정답 높이 지도를 attention 으로 골라 보게 하고, student 는 센서로 추정한 지도로 teacher 를 따라 배우게 나눴다.
- 결과: teacher m30001 이 12 가지 지형 × 10 단계에서 목표 도달 90.00 % 를 냈다.
- 의미: 지형을 보고 넘는 걸음을 따로 가졌지만, 실기 student 가 승인 전이라 실기 보행은 START 로만 검증했다.

**4. 지형을 배운 뒤 흔들림을 잡은 판을 정본으로.**
- 문제: 앞 저장본 m15500 위에 지형 단계를 더 배운 판 (E2b) 은 저속에서 몸이 더 흔들렸다.
- 판단: E2b 위에 Sport 모드 걸음을 본뜨는 스타일 보상 (0.4) 과 방향 유지 보상 (1.0) 을 더해 250 회 더 배웠다. 다섯 축 성적을 모두 보고 골랐다.
- 결과: E2b 대비 저속 몸 굴림 각속도 rms 가 0.312 에서 0.249 로 줄었고, 지형 일곱 칸 중 다섯 칸에서 비교 후보보다 높았다. 이 판이 정본 m20500 이다.
- 의미: 정본은 앞으로 비교할 기준 저장본이다. 진 칸 (상자 L3) 과 약점도 [계보 8 문서](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261129-lineage-8-canon-gamp3s2-m250.md) 에 함께 남겼다.

**5. 실기 떨림은 정책이 아니라 실행 박자에서 잡았다.**
- 문제: 처음 Jetson 에 올렸을 때 제어 지연으로 관절이 튀었다 (맨 위 GIF 왼쪽).
- 판단: 정책을 다시 학습하지 않고 실행기를 고쳤다. 제어 박자를 절대 시각에 묶고, CPU 코어마다 일을 나누고, 모드 명령을 따로 뗐다.
- 결과: 지연 p99 가 44.4 ms 에서 20.1 ms 로 줄었고 같은 정책이 복도를 걸었다 (가운데).
- 의미: 실기 걸음이 나쁠 때는 다시 학습하기 전에 실행 박자부터 잰다.

**6. 시뮬 · 앱 · 실기를 한 계약으로 묶었다.**
- 문제: 학습 코드 (PyTorch), Jetson 실행기 (onnxruntime C++), 앱 시뮬 (Node · 브라우저) 이 같은 정책을 다르게 읽을 수 있었다.
- 판단: 정책마다 입출력 이름 · 순서 · 관절 순서 · action scale · PD 이득을 적은 `contract.json` 과 시험 벡터, sha256 을 ONNX 와 한 묶음으로 냈다.
- 결과: 세 자리의 출력 차이와 파일 sha 를 숫자로 대조한다 (위 절).
- 의미: 앱에서 본 시뮬 걸음과 실기 걸음이 같은 정책이다.

## 아쉬운 점과 다음 걸음

| 못 한 것 | 실패에서 얻은 것 | 다음 |
|---|---|---|
| 저속 걸음 보완을 끝내지 못했다. m20500 은 앞 저장본 m15500 보다 저속에서 아직 더 흔들린다 | 지형 학습이 저속 걸음을 흔든다는 것을 다섯 축 평가로 판마다 볼 수 있었다 | 저속 명령 구간을 지형 학습과 함께 지키는 단계를 따로 둔다 |
| Classic 과 Sports 걸음을 섞은 것보다 나은 판을 내지 못했다 | 순정 걸음을 본뜨는 스타일 보상은 흔들림을 줄였지만 순정 걸음을 넘게 하지는 못했다 | 실기 걸음 기록으로 시뮬 평가 기준을 다시 맞춘다 |
| L5 이상의 여러 지형을 넘지 못했다. 12/04 지형을 더 넣은 두 갈래 (2,000 회) 는 구멍 칸에서 정본보다 나빠 채택하지 않았다 | 지형을 넓히면 이미 되던 칸이 무너질 수 있어 정본과 같은 칸으로 비교해야 했다 | 지형을 넓힐 때 정본 칸 성적을 관문으로 건다 |
| 실기 계단 내리기에서 m20500 이 m15500 보다 무겁게, 두 뒷다리를 동시에 끌듯 내려온다 (팀장 실기 관찰) | 시뮬 성적이 나아진 판이 실기의 특정 동작에서는 나빠질 수 있다 | 계단 내리기 자세를 시뮬 평가 항목에 넣는다 |
| AME-2 를 실기에서 걷게 하지 못했다 (student 승인 전) | teacher 와 student 를 나눈 구조는 시뮬에서 90.00 % 까지 확인했다 | student 를 마쳐 실기 Jetson 에 올린다 |

## 정책 묶음 형식

`release/policies/<이름>/` 한 폴더가 정책 하나입니다.

| 파일 | 무엇 |
|---|---|
| `<이름>_map_on.onnx` · `<이름>_map_off.onnx` | 복원 지도를 쓰는 판과 몸 감각만 쓰는 판 (START). AME-2 는 ONNX 하나 |
| `contract.json` | 입출력 이름 · 순서 · 관절 순서 · action scale · PD 이득 · 모델 sha |
| `CONTRACT.md` | 앞 판과 달라진 것만 적은 조건표 |
| `parity.json` | PyTorch 대 onnxruntime 최대 차이 |
| `test_vectors_*.json` · `.npz` | 평지 20 스텝 입력과 기대 출력 |
| `SHA256SUMS` | 파일마다 sha256 |

> 지금 `release/policies/` 에 든 것은 11/19 에 묶은 앞 저장본 (`start-m15500` · `ame2-m27001`) 입니다. 정본 START m20500 · AME-2 m30001 묶음으로는 아직 바꾸지 않았고, 형식은 같습니다.

## 재현

묶음 무결성 확인:

```bash
git clone https://github.com/foothold-project/foothold-go2
cd foothold-go2/release/policies/start-m15500
sha256sum -c --ignore-missing SHA256SUMS
```

ONNX 출력을 시험 벡터와 대조 (같은 폴더에서):

```bash
pip install onnxruntime numpy
python - <<'PY'
import json, numpy as np, onnxruntime as ort
d = json.load(open("test_vectors_flat20.json"))
s = ort.InferenceSession(next(iter(d["onnx"])), providers=["CPUExecutionProvider"])
dt = {"tensor(float)": np.float32, "tensor(bool)": np.bool_}
worst = 0.0
for x, y in zip(d["inputs"], d["expected"]):
    feed = {k: np.asarray(v, dtype=dt[d["input_types"][k]]).reshape(d["input_shapes"][k]) for k, v in x.items()}
    out = dict(zip([o.name for o in s.get_outputs()], s.run(None, feed)))
    worst = max(worst, float(np.abs(out["action"] - np.asarray(y["action"])).max()))
print(f"max |action diff| = {worst:.2e} (tolerance {d['tolerance']})")
PY
```

학습과 평가는 [foothold-lab](https://github.com/foothold-project/foothold-lab), 실기 실행기와 관제 앱은 [foothold-app](https://github.com/foothold-project/foothold-app) 의 `apps/agent` 에 있습니다. 실기 송신 전에는 [AGENTS.md](AGENTS.md) 5a 절의 저수준 관문 (E-stop · 2 인 매달기 시험 등) 을 지납니다.

## 함께 보기

| 저장소 | 하는 일 |
|---|---|
| **foothold-go2** (여기) | 실기 이식 계약과 정책 묶음 |
| [foothold-lab](https://github.com/foothold-project/foothold-lab) | 학습 · 실험 · 연구 기록 |
| [foothold-app](https://github.com/foothold-project/foothold-app) | 관제 웹 · 관제 서버 · Jetson 에이전트 |
| [foothold-site](https://github.com/foothold-project/foothold-site) | 공개 연구 기록 사이트 |

- 최종 발표 (12/10): [발표 덱 html](https://foothold-project.vercel.app/assets/final-deck-1210/deck.html) · [최종 보고서](https://foothold-project.vercel.app/deliverable-final-report.html)
- MVP 종합보고서 (rsl_rl 기준): [PDF](https://foothold-project.vercel.app/assets/deliverables/mvp-submission.pdf) · [MVP 발표 덱](https://foothold-project.vercel.app/assets/mvp-deck/index.html)

## 감사

[Isaac Lab](https://github.com/isaac-sim/IsaacLab) · [rsl_rl](https://github.com/leggedrobotics/rsl_rl) (학습 틀과 출발점 정책), START · AME-2 논문 저자들 (보행 구조의 바탕), [Unitree Robotics](https://github.com/unitreerobotics) (Go2 와 SDK), 인공지능사관학교 7 기 운영진과 멘토께 감사드립니다.
