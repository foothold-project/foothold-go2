<!--
분류: 공개 README (foothold-go2 · 조직 얼굴 저장소)
작성: Claude 작업자 (오흥재 지시, task_5ca367ec6f20) · 2026-12-19 20:4x
근거: 최종 발표 덱 (12/10) 노트 · foothold-lab 계보 8 문서 (Gamp3s2 m250) · v2 종합보고서 (09/28) · ckpt-check-0423 (12/08) · release/policies 조건표
요지: Isaac Lab 에서 학습한 보행 정책 (START m20500 · AME-2 m30001) 을 ONNX 계약으로 묶어 실기 Go2 X 의 Jetson 에 올린 과정과 판단
상태: 초안 · PR 검토 전
-->

# FOOTHOLD · Go2

**시뮬에서 학습한 험지 보행 정책을 실기 Unitree Go2 X 에 올린 저장소**

Reinforcement-learned terrain locomotion for a real Unitree Go2 X: from Isaac Lab training to an ONNX policy contract running on the onboard Jetson.

[![Live app](https://img.shields.io/badge/live%20app-app.foothold--project.dev-0e7a6e)](https://app.foothold-project.dev)
[![Research log](https://img.shields.io/badge/research%20log-foothold--project.vercel.app-161c26)](https://foothold-project.vercel.app)
[![Org](https://img.shields.io/badge/GitHub-foothold--project-161c26?logo=github)](https://github.com/foothold-project)
![Robot](https://img.shields.io/badge/robot-Unitree%20Go2%20X-4a5566)
![Sim](https://img.shields.io/badge/sim-Isaac%20Lab%20v2.3.2-76b900)

인공지능사관학교 7 기 실증 02 팀 FOOTHOLD 의 결과물입니다. 2026-12-10 최종 발표에서 정보통신산업진흥원장상 (우수상) 을 받았습니다.

<p align="center">
  <img src="docs/media/real-before-after.gif" width="600" alt="실기 Go2 X 보행. 왼쪽은 처음 올렸을 때 제어 지연으로 관절이 튀는 모습, 오른쪽은 실행 박자를 고친 뒤 같은 정책으로 걷는 모습">
  <br>
  <sub>실기 Go2 X. 왼쪽: 처음 올렸을 때 제어 지연으로 관절이 튐. 오른쪽: 실행 박자를 고친 뒤 같은 정책 (START) 으로 걸음.</sub>
</p>

## 한눈에

```mermaid
flowchart LR
  A["Isaac Lab 학습<br/>START · AME-2<br/>(foothold-lab)"] --> B["정책 묶음<br/>ONNX + contract.json<br/>+ 시험 벡터 · sha256"]
  B --> C["같은 출력 확인<br/>PyTorch 대 onnxruntime"]
  C --> D["Jetson Orin NX<br/>실행기 (foothold-app)"]
  D --> E["Go2 X<br/>12 관절 LowCmd"]
  E -. "관절 기록" .-> F["시뮬 재생<br/>실기와 걸음 통계 대조"]
  F -.-> A
```

| 장비 | 값 |
|---|---|
| 로봇 | Unitree Go2 X (12 관절) |
| 로봇 안 컴퓨터 | Jetson Orin NX 16GB |
| 센서 | Intel RealSense D435i (깊이) · Unitree L2 (라이다) · IMU |
| 학습 | Isaac Sim 5.1 · Isaac Lab v2.3.2 · PhysX · PyTorch 2.7 |
| 명령 | 앞뒤 속도 · 옆 속도 · 회전, 세 개 |

## 결과

| 정책 | 저장본 | 시뮬 성적 | 실기 |
|---|---|---|---|
| **START** (명령대로 걷기) | m20500 · 원본 이름 Gamp3s2 m250 raw · 누적 20,900 회 · 6,144 환경 | 13 가지 명령 × 지도 셋 시험에서 64 대 중 가장 나쁜 경우에도 63 대가 끝까지 섬 | Go2 X 에서 보행 검증 |
| **AME-2** (지형을 보고 넘기) | m30001 · teacher · 누적 30,001 회 · 4,096 환경 | 12 가지 지형 × 10 단계, 48,000 에피소드에서 목표 도달 90.00 % | 시뮬 검증. 앱 서버 시뮬 로봇이 이 정책으로 걸음 |
| 출발점: NVIDIA rsl_rl rough 정책 | 배포본 | 학습에 없던 여덟 지형 43.9 % | 쓰지 않음 |
| 우리 MVP (rsl_rl 기반 v2) | v2g2-feetair01 iter3000 | 같은 여덟 지형 88.5 % (징검돌만 8.0 %) | 쓰지 않음 |

실기와 시뮬 걸음 대조 (2026-11-23 실기 관절 기록을 시뮬에서 그대로 재생, 일곱 구간 중 네 쌍):

| 걸음 통계 | 실기 | 시뮬 |
|---|---|---|
| 엉덩이 좌우 흔들림 · 빠른 걸음 | 0.317 rad | 0.285 rad |
| 엉덩이 좌우 흔들림 · 대각 | 0.589 rad | 0.575 rad |
| 발 들기 · 빠른 걸음 | 0.083 m | 0.076 m |
| 계단 오르기 · 몸 굴림 | 6.3° | 6.2° |

<p align="center">
  <img src="docs/media/sim-real-replay.gif" width="560" alt="왼쪽은 시뮬에서 재생한 관절 기록, 오른쪽은 같은 시각의 실기 Go2 X 영상">
  <br>
  <sub>왼쪽: 실기 관절 기록을 시뮬에서 재생. 오른쪽: 같은 구간의 실기 Go2 X.</sub>
</p>

## 기술 여정: 무엇을 왜 그렇게 정했나

### 1. 출발점은 NVIDIA rsl_rl 정책이었고, 관측이 모자랐다

- **문제.** Isaac Lab 이 주는 Go2 rough 정책은 학습에 없던 여덟 지형에서 43.9 % 만 통과했다.
- **판단.** MVP 단계에서는 rsl_rl PPO 틀은 그대로 두고 보상 · 명령 범위 · 학습 지형만 바꿨다. 한 번에 하나만 바꾸고 기준 곡선과 대조했다.
- **결과.** v2 가 같은 여덟 지형에서 88.5 % 를 냈다. 일곱 지형은 99.7 % 이상이었지만 징검돌은 8.0 % 에 머물렀다.
- **의미.** 몸 감각만 쓰는 정책으로는 디딜 곳을 고를 수 없다. 보상을 더 만지는 대신 높이 지도를 관측에 넣는 쪽으로 방향을 바꿨다 ([v2 종합보고서](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20260928-v2-mvp-report.md)).

### 2. START: 기본 명령을 먼저 익히고 지형으로 넘어갔다

- **문제.** 원래 START 논문은 지형 학습을 전진 명령으로만 한다. 관제 앱에서 로봇을 몰려면 옆걸음 · 회전 · 후진도 지형 위에서 돼야 했다.
- **판단.** 앞뒤 · 옆 · 회전 세 명령을 평지에서 먼저 익힌 뒤 지형 단계로 넘겼다. 깊이 영상에서 높이 지도를 복원하고, 암묵 추정기로 몸 상태를 추정해 actor 에 넣었다.
- **결과.** 13 가지 명령과 지도 세 가지 (정답 · 복원 · 끔) 를 조합한 시험에서 64 대 중 가장 나쁜 경우에도 63 대가 끝까지 섰다.
- **의미.** 처음 보는 험지에서도 명령한 방향으로 걷는다. 지도가 끊기면 지도 끔 판으로 넘어가도록 ONNX 를 둘 (map_on · map_off) 묶었다.

### 3. AME-2: 두 발 논문을 네 발 Go2 에 맞게 다시 풀었다

- **문제.** AME-2 는 이족 보행을 위한 구조다. 다리 수 · 관절 수 · 발 디딤 방식이 Go2 와 다르다.
- **판단.** teacher 는 정답 높이 지도를 보고 attention 으로 지도 위 어디를 볼지 고르게 했다. student 는 센서로 추정한 지도로 teacher 를 따라 배우게 나눴다.
- **결과.** teacher m30001 이 12 가지 지형 × 10 단계에서 목표 도달 90.00 % 를 냈다.
- **의미.** 지형을 보고 넘는 걸음과 명령대로 걷는 걸음을 따로 갖게 됐다. 실기 student 는 아직 승인 전이라 실기 보행 검증은 START 로만 했다.

### 4. 정본을 성적표 전체로 골랐다 (START m15500 → m20500)

- **문제.** 정본 3 m15500 은 지형을 배우기 전의 기본 보행이었다. 그 위에 지형 단계 (평균대 등) 를 더 배운 판 (E2b) 은 저속에서 몸이 더 흔들렸다.
- **판단.** E2b 위에 실기 Sport 모드 걸음을 본뜨는 스타일 보상 (0.4) 과 방향 유지 보상 (1.0) 을 더해 250 회 더 배웠다. 고를 때는 다섯 축 성적을 모두 보고, 진 칸도 기록에 남겼다.
- **결과.** E2b 대비 저속 몸 굴림 각속도 rms 가 0.312 에서 0.249 로 줄었다. 지형 일곱 칸 중 다섯 칸에서 비교 후보보다 높았고, 상자 L3 는 낮았다. m15500 보다는 저속 흔들림이 아직 크다.
- **의미.** 정본은 앞으로 비교하고 보완할 기준 저장본이다. 모든 목표를 통과했다는 뜻은 아니어서, 진 칸도 같은 문서에 남겼다 ([계보 8 문서](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261129-lineage-8-canon-gamp3s2-m250.md)).

### 5. 실기에서는 정책보다 실행 박자가 먼저였다

- **문제.** 처음 Jetson 에 올렸을 때 제어 지연으로 관절이 튀고 보행이 불안했다 (위 GIF 왼쪽).
- **판단.** 정책을 다시 학습하지 않고 실행기를 고쳤다. 제어 박자를 절대 시각에 묶고, CPU 코어마다 일을 나누고, 모드 명령을 따로 뗐다.
- **결과.** 지연 p99 가 44.4 ms 에서 20.1 ms 로 줄었고, 같은 정책이 복도에서 안정적으로 걸었다 (위 GIF 오른쪽).
- **의미.** 실기 걸음이 나쁠 때는 정책을 다시 학습하기 전에 실행 박자부터 잰다.

### 6. 시뮬과 실기를 같은 계약으로 묶었다

- **문제.** 학습 코드 (PyTorch) 와 Jetson 실행기 (onnxruntime C++) 와 앱 시뮬 (Node · 브라우저) 이 같은 정책을 다르게 읽을 수 있었다.
- **판단.** 정책마다 ONNX 와 함께 입출력 이름 · 순서 · 관절 순서 · action scale · PD 이득을 적은 `contract.json`, 시험 벡터, sha256 을 한 묶음으로 냈다. 실기 관절 기록은 시뮬에서 재생해 걸음 통계로 대조했다.
- **결과.** PyTorch 와 onnxruntime CPU 출력 차이가 최대 7.48e-6 (기준 1e-4) 이었다 (start-m15500 묶음 기준). 브라우저 · 서버 시뮬 · Jetson 의 START 파일은 sha 가 모두 같다.
- **의미.** 앱 · 서버 · 실기 어디서 걸어도 같은 정책이라는 것을 숫자로 확인할 수 있다.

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

> 지금 `release/policies/` 에 든 것은 11/19 에 묶은 앞 판 (`start-m15500` · `ame2-m27001`) 입니다. 정본 START m20500 · AME-2 m30001 묶음으로는 아직 바꾸지 않았습니다. 형식은 같습니다.

## 재현

### 묶음 무결성 확인

```bash
git clone https://github.com/foothold-project/foothold-go2
cd foothold-go2/release/policies/start-m15500
sha256sum -c --ignore-missing SHA256SUMS
```

### ONNX 출력을 시험 벡터와 대조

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

### 학습 · 평가

학습과 평가 코드, 실험 기록은 [foothold-lab](https://github.com/foothold-project/foothold-lab) 에 있습니다. 실기 실행기와 관제 앱은 [foothold-app](https://github.com/foothold-project/foothold-app) 의 `apps/agent` 에 있습니다.

### 실기에 올리기 전

실기 송신 전에는 [AGENTS.md](AGENTS.md) 5a 절의 저수준 관문 (E-stop · 2 인 매달기 시험 등) 을 지납니다. 로봇이 다칠 수 있는 명령은 팀장 동의 아래에서만 보냅니다.

## 저장소 관계

| 저장소 | 맡은 일 |
|---|---|
| **foothold-go2** (여기) | 실기 이식 계약과 정책 묶음 |
| [foothold-lab](https://github.com/foothold-project/foothold-lab) | 학습 · 실험 · 연구 기록 |
| [foothold-app](https://github.com/foothold-project/foothold-app) | 관제 웹 · 8830 서버 · Jetson 에이전트 |
| [foothold-site](https://github.com/foothold-project/foothold-site) | 공개 연구 기록 사이트 |
| [foothold-brand](https://github.com/foothold-project/foothold-brand) | 디자인 |

학습 · 실기 · 서비스는 바뀌는 속도와 검증 방법이 달라 저장소를 나눴습니다.

## 산출물

- 최종 발표 (12/10): [발표 덱 html](https://foothold-project.vercel.app/assets/final-deck-1210/deck.html) · [안내 쪽](https://foothold-project.vercel.app/deliverable-final-presentation.html) · [최종 보고서](https://foothold-project.vercel.app/deliverable-final-report.html)
- MVP 종합보고서 (rsl_rl 기준): [PDF](https://foothold-project.vercel.app/assets/deliverables/mvp-submission.pdf) · [html](https://foothold-project.vercel.app/assets/deliverables/mvp-submission-presented.html) · [MVP 발표 덱](https://foothold-project.vercel.app/assets/mvp-deck/index.html)
- [전체 산출물 목록](https://foothold-project.vercel.app/deliverables.html)

## 감사

- [Isaac Lab](https://github.com/isaac-sim/IsaacLab) · [rsl_rl](https://github.com/leggedrobotics/rsl_rl): 학습 틀과 출발점 정책
- START · AME-2 논문 저자들: 보행 구조의 바탕
- [Unitree Robotics](https://github.com/unitreerobotics): Go2 와 SDK
- 인공지능사관학교 7 기 운영진과 멘토
