<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/foothold-project/foothold-brand/main/assets/logo/v1/foothold-lockup-primary-dark.svg">
    <img src="https://raw.githubusercontent.com/foothold-project/foothold-brand/main/assets/logo/v1/foothold-lockup-primary-light.svg" width="320" alt="FOOTHOLD">
  </picture>
</p>

<h2 align="center">시뮬에서 배운 험지 보행을 실기 Go2 X 에 올리다</h2>

<p align="center">Reinforcement-learned terrain locomotion on a real Unitree Go2 X, from Isaac Lab training to an ONNX policy contract on the onboard Jetson.</p>

<p align="center"><b>한국어</b> · <a href="README.en.md">English</a></p>

<p align="center">
  <b>채용 데모</b> (계정 불필요 · 모의 기체) ·
  <a href="https://demo.foothold-project.dev"><b>바로 체험</b></a> ·
  <a href="https://foothold-project.vercel.app/hiring-demo#/video"><b>영상으로 보기</b></a>
</p>

<p align="center">
  <a href="https://app.foothold-project.dev"><img src="https://img.shields.io/badge/operations%20app-login%20required-4a5566" alt="Operations app (login required)"></a>
  <a href="https://foothold-project.vercel.app"><img src="https://img.shields.io/badge/research%20log-foothold--project.vercel.app-161c26" alt="Research log"></a>
  <a href="https://foothold-project.vercel.app/deliverables.html"><img src="https://img.shields.io/badge/deliverables-final%20deck%20%C2%B7%20reports-4a5566" alt="Deliverables"></a>
  <img src="https://img.shields.io/badge/robot-Unitree%20Go2%20X-4a5566" alt="Robot">
  <img src="https://img.shields.io/badge/sim-Isaac%20Lab%20v2.3.2-76b900" alt="Isaac Lab">
</p>

<p align="center">
  <img src="docs/media/hero4.gif" width="800" alt="네 칸. 처음 Jetson 에 올렸을 때 지연으로 관절이 튀는 실기 Go2 X, 실행 박자를 고친 뒤 같은 정책으로 걷는 실기, 2026-11-23 실기 관절 기록을 시뮬에서 재생한 장면, 같은 시각의 실기 영상">
</p>
<p align="center"><sub>왼쪽 둘은 같은 START 정책을 처음 올렸을 때와 실행 박자를 고친 뒤입니다. 오른쪽 둘은 11/23 실기 관절 기록 (2.0 ~ 12.0 초) 을 시뮬에서 재생한 것과 그 시각의 실기 영상으로, 같은 시각에 맞춰 돌아갑니다.</sub></p>

&nbsp;

Go2 에게 사람이 주는 명령은 앞뒤 속도 · 옆 속도 · 회전, 세 개뿐입니다. 이 명령을 열두 관절의 목표 각으로 바꾸는 보행 정책을 Isaac Lab 에서 강화학습으로 만들었고, ONNX 와 계약 파일로 묶어 Go2 X 안의 Jetson Orin NX 에서 돌렸습니다. 이 저장소는 그 계약과 정책 묶음, 시뮬과 실기를 맞대 본 방법을 담고 있습니다.

| | |
|---|---|
| 과정 | 인공지능사관학교 7 기 실증 02 팀 FOOTHOLD. 2026-12-10 최종 발표에서 정보통신산업진흥원장상 (우수상) |
| 기간 | 2026-08-07 저장소 시작 · 08-20 착수 · 09-30 MVP 중간 발표 · 12-01 산출물 제출 · 12-10 최종 발표 |
| 학습 | Isaac Lab v2.3.2 · rsl_rl PPO. START 는 RTX 5080 한 대 3,072 환경으로 시작해 EX-42 E0 (11/11) 부터 두 대를 묶어 3,072 환경씩 (6,144). AME-2 는 Runpod RTX 4090 에서 4,096 환경 |
| 실기 | Unitree Go2 X · Jetson Orin NX · 깊이 카메라 D435i |

## 팀

| 이름 | 포지션 | 맡은 일 |
|---|---|---|
| 오흥재 (팀장) | Physical AI Robotics Lead | 팀 총괄 · START 보행 정책 학습 · 실기 Go2 X 통합 · 관제 앱과 LiDAR SLAM 최종 재구현과 통합 |
| 임석헌 | Robot Learning Engineer | AME-2 사족보행 이식 · 험지 정책 학습 |
| 오현민 | Robot Operations Engineer | 로봇 관제 · 연결 · 앱 시뮬 통합 시스템 초기 구현 |
| 이민우 | Autonomous Navigation Engineer | 라이다 기반 자율 주행 초기 구현 (Point-LIO · SLAM) · Nav2 · A* |

팀 구성과 역할은 [팀 구성 문서](https://github.com/foothold-project/foothold-lab/blob/main/deliverables/final/team-roles.md) 에 있습니다.

## 결과

| 정책 | 정본 | 시뮬 성적 | 실기 |
|---|---|---|---|
| START · 명령대로 걷기 | START m20900 (원본 실행 이름 Gamp3s2 m250 raw · 누적 PPO 학습 20,900 회) | 기본 명령 13 가지 × 지도 셋에서 64 대 중 가장 나쁜 경우에도 63 대가 끝까지 섬 | Go2 X 에서 보행 검증 |
| AME-2 · 지형을 보고 넘기 | m30001 (teacher · 누적 30,001 회) | 12 가지 지형 × 10 단계, 48,000 에피소드에서 목표 도달 90.00 % | teacher m30001 은 시뮬 전용입니다 (앱 서버 시뮬 로봇이 이것으로 걷습니다). Jetson 에는 이 teacher 로 증류한 student m20000 과 mapper 를 올려 깊이 처리를 돌렸습니다 (12/03). START 에서 AME-2 로 넘어가는 연결과 실기 보행 검증은 하지 못했습니다. 12/09 시연에서는 AME-2 다리가 Jetson 코어 60 % 를 늘 먹어 다른 보행이 무거워져 AME-2 를 껐습니다 |

## 두 정책의 구조

<p align="center">
  <img src="docs/media/start-structure.jpg" width="760" alt="START 구조. 깊이 영상 2 × 60 × 60 이 거친 지도와 U-Net 다듬기를 거쳐 복원 지도 32 × 16 이 되고, 몸 감각 이력 10 × 45 와 함께 추정기 (GRU · transformer) 로 들어가 잠재 51 을 거쳐 관절 목표 12 를 낸다">
</p>
<p align="center"><sub>START. 깊이 영상에서 높이 지도를 복원하고, 몸 감각 이력과 함께 추정기에 넣어 관절 목표를 냅니다. 정답 지도는 학습 때만 씁니다.</sub></p>

<p align="center">
  <img src="docs/media/ame2-structure.jpg" width="760" alt="AME-2 구조. 높이 지도 29 × 13 에서 시선 창 12 × 10 을 attention 으로 골라 보고, 몸 상태 128 · 전역 요약 64 · attention 96 을 묶어 관절 목표 12 를 낸다">
</p>
<p align="center"><sub>AME-2. 높이 지도 가운데 볼 곳을 attention 으로 고릅니다. 명령은 속도가 아니라 목표 지점 [x, y, sin, cos] 입니다.</sub></p>

9 월 말 [방향 문서](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20260929-locomotion-direction.md) 에서 AME-2 · MARG · START 셋을 견줬습니다. START 는 깊이와 몸 감각 이력으로 지형을 복원해 듬성한 발판을 딛는 구조였고, AME-2 는 목표 지점을 향해 험지를 넘는 과제와 attention 지형 표현, teacher · student 학습을 묶은 구조였습니다. 10/18 섞어 쓰던 모듈 조합을 멈추고 논문에 충실하게 다시 설계하기로 했고, 본선을 START (보행) 와 HiPAN (항법) 으로 정했습니다. AME-2 는 논문 학습 예산이 RTX 4090 기준 ANYmal-D 약 60 GPU 일 · TRON1 약 30 GPU 일이라 우리 장비로는 마감 안에 같은 반복 수를 채울 수 없어 본선에서 뺐고, 팀원 임석헌이 Runpod 에서 따로 이어 갔습니다.

| | 원 논문 | FOOTHOLD |
|---|---|---|
| START 지형 위 명령 | 전진 | 앞뒤 · 옆 · 회전 조합 기본 명령 13 가지 |
| START 학습 순서 | 지형 학습 | 평지에서 기본 명령을 먼저 쌓고 (EX-40 · 41), 복원 지도 (EX-42 0 단계) 를 거쳐 지형 단계 |
| START 지도 | 깊이로 복원한 높이 지도 | 정답 지도 · 복원 지도 · 지도 끔 세 가지 모두에서 걷게 평가. 실기 ONNX 도 map_on · map_off 둘 |
| AME-2 로봇 | 논문 실험은 사족 ANYmal-D 와 이족 LimX TRON1, 공개 코드의 teacher 는 이족 (휴머노이드) G1 | 공개 코드 teacher 를 Go2 로 옮김 (Kp 25 · Kd 0.5 · 50 Hz · 지도 29 × 13). 처음 v1 ~ v14 는 직접 구현했으나 12 종 험지에서 네 발 점프 걸음이 나와 공개 코드 이식으로 바꿈 |

## START 를 쌓은 순서

<p align="center">
  <img src="docs/media/curriculum.png" width="820" alt="START 커리큘럼 단계 그림. EX-40 (m0 ~ 6000), EX-41 (~ 12000, 정본 m12000), EX-42 0 단계 복원 지도 (~ 13000), E0 · E1 · E1F 느린 걸음 (~ 15500, 정본 3), E2 지형 (~ 20,650, E2b), Gamp3s2 흔들림 보완 (~ 20,900, 정본 m20900)">
</p>

단계마다 막힌 곳과 바꾼 조건은 lab 의 계보 문서에 실측과 함께 있습니다: [계보 0 왜 EX-40](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261108-lineage-0-why-ex40.md) · [계보 1 EX-40](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261108-lineage-1-ex40.md) · [EX-41 정본 m12000](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261107-ex41-canon-m12000.md) · [계보 4 0 단계](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261108-lineage-4-ex42-stage0.md) · [계보 5 느린 걸음](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261119-lineage-5-ex42-m12000-to-m15500.md) · [계보 7 지형](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261119-lineage-7-ex42-terrain-1119.md) · [계보 8 정본 채택](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261129-lineage-8-canon-gamp3s2-m250.md).

## 시뮬과 실기를 맞대다

2026-11-23 실기 관절 기록을 시뮬에서 그대로 재생해 일곱 구간을 대조했습니다. 맨 위 GIF 의 오른쪽 두 칸이 그 기록입니다. 그중 네 쌍입니다.

| 걸음 통계 | 실기 | 시뮬 |
|---|---|---|
| 엉덩이 좌우 흔들림 · 빠른 걸음 | 0.317 rad | 0.285 rad |
| 엉덩이 좌우 흔들림 · 대각 | 0.589 rad | 0.575 rad |
| 발 들기 · 빠른 걸음 | 0.083 m | 0.076 m |
| 계단 오르기 · 몸 굴림 | 6.3° | 6.2° |

걸음 통계 대조이고 관절별 시계열 오차는 재지 않았습니다. 남은 차이는 몸 좌우 흔들림으로, 실기가 시뮬의 1.0 ~ 1.7 배입니다.

정책 쪽에서는 PyTorch 와 onnxruntime CPU 출력 차이를 시험 벡터로 잽니다 (앞 저장본 묶음 start-m15500 에서 최대 7.48e-6, 기준 1e-4). Jetson 실행기와 에이전트는 정본 START 두 ONNX (map_on `b1437db3f03f…` · map_off `d2b1c4ed775d…`) 의 sha256 을 코드에 박아 두고, 맞지 않으면 읽지 않습니다.

<p align="center">
  <img src="docs/media/system.jpg" width="820" alt="웹 · 폰 앱에서 앱 서버를 거쳐 로봇 안 Jetson 의 에이전트 · 모드 관리자 · 저수준 실행기로, 그리고 Go2 몸의 모터와 센서로 이어지는 시스템 그림">
</p>
<p align="center"><sub>사람 (웹 · 폰) → 앱 서버 → 로봇 안 Jetson (에이전트 · 모드 관리자 · 저수준 실행기) → Go2 몸. 걸음 계산은 로봇 안에서만 돕니다.</sub></p>

## 기술 여정

결정마다 문제 · 판단 · 결과 · 의미 순서로 적었고, 끝에 근거 문서를 달았습니다.

### 1. NVIDIA 정책에서 이어 배우기를 버리고 처음부터

- 문제: MVP 의 첫 배포본 foothold-v1 은 NVIDIA Go2 rough 저장본에서 1,501 회 이어 배운 것이었는데, 명령이 전진 0.5 ~ 1.5 m/s 하나뿐이었습니다. 옆 · 회전 명령 범위는 0 이었습니다. 같은 rsl_rl 틀에서 보상 · 명령 · 지형을 바꾼 v2 는 학습에 없던 여덟 지형에서 88.5 % 를 통과했지만 징검돌은 8.0 % 였습니다.
- 판단: 9 월 말 이어 배우기를 버리고 처음부터 학습으로 돌아섰고, 10 월에 부모 저장본을 이어 붙이던 방식을 EX-40 에서 m0 부터 한 프로세스 · 한 설정으로 다시 쌓았습니다.
- 결과: EX-40 m6000 이 평지 · 낮은 지형 13 명령 26 칸에서 모두 64 대 중 60 대 이상 살았고, 서 있기는 지도 셋 모두 64/64 였습니다.
- 의미: 명령을 처음부터 넓게 배운 몸이 생겨서, 그 위에 지도와 지형을 얹을 수 있었습니다. 근거: [계보 0](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261108-lineage-0-why-ex40.md) · [계보 1](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261108-lineage-1-ex40.md) · [v2 종합보고서](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20260928-v2-mvp-report.md)

### 2. 느린 걸음 0.1 m/s 에서 엿새

- 문제: 지형으로 넘어가기 직전 저장본 m13250 은 느린 전진 0.1 m/s 를 시키면 시킨 속도의 0.11 배만 갔습니다. 거의 서 있었습니다.
- 판단: 11/13 결정으로 느린 전진은 반드시 배워 넣고, 기본 보행 구간은 회차 예산 밖에 두고 지형에 20,000 회를 쓰기로 했습니다. 같은 출발점 m13250 에서 처방을 하나씩 바꿔 다시 쌓았습니다. 발 미끄러짐 벌점 −0.15, 느린 명령 몫 0.2 → 0.5, 느린 진행 보상, 작은 잡음 환경을 차례로 넣었고, 판정은 순간 속도 대신 0.5 초 창 평균으로 바꿨습니다.
- 결과: 오르다 무너지기를 되풀이하다가, 지각 학습률을 2.5e-4 로 단계 내내 고정한 v29c 에서 m750 추종 비가 0.920 (GT) · 0.916 (PRED) 까지 올랐습니다. 11/11 ~ 11/16 사이 E1 실행 폴더가 44 개 생겼고, 3,500 회를 더 배운 m15500 이 정본 3 이 되었습니다.
- 의미: 결과를 보고 설정을 그때그때 바꾸는 동안에는 풀리지 않았고, 고정한 판에서 풀렸습니다. 지형 단계에서도 50 회마다 느린 전진을 재는 탐침을 두었습니다. 근거: [계보 5](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261119-lineage-5-ex42-m12000-to-m15500.md) 3 절

### 3. 지형을 「행동 묶음」 으로 다시 짰다

- 문제: 정본 3 에서 지형 학습 (E2) 을 시작하자, 징검돌 열이 들어간 판은 느린 전진이 300 회 언저리에서 꺾였고, 꺾임을 막으면 징검돌 생존이 늘지 않았습니다.
- 판단: 11/18 밤 지형을 종류별이 아니라 행동 묶음으로 다시 짰습니다 (E2 틈 · 넓은 빔 · 평균대 → E3 → E4 → E5 섞기). 11/19 하루 동안 빔 메시 등 원인 셋을 차례로 고쳤습니다.
- 결과: 넓은 빔은 32 대 중 0 대에서 32 대 (L2) 로 올랐고, 느린 전진은 0.089 ~ 0.106 m/s 로 경보선 0.080 위를 지켰습니다. 틈 셋과 평균대는 L1 에서도 판정 줄 아래였습니다.
- 의미: 지형을 넓히면 이미 되던 걸음이 무너질 수 있어서, 기본 걸음 탐침을 학습 내내 함께 돌렸습니다. 근거: [계보 7](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261119-lineage-7-ex42-terrain-1119.md)

### 4. 다섯 축을 다 보고 정본을 골랐다

- 문제: 지형을 배운 E2b (누적 20,650) 는 저속에서 몸이 더 흔들렸습니다.
- 판단: E2b 를 부모로 AMP 걸음 꼴 보상 (weight 0.4) 을 더해 250 회 배운 Gamp3s2 m250 과 비교 후보 s4 를 같은 장치 · 시드 짝으로 비교했습니다. 저속 흔들림 · 빠른 걸음 · 지형 · 밀기 · 명령 전환 다섯 축입니다.
- 결과: 저속 몸 굴림 각속도 rms 가 0.312 에서 0.249 로 줄었고, 지형 일곱 칸 중 다섯 칸에서 s4 보다 높았습니다. 상자 L3 은 나빠졌습니다 (GT 238 → 175 / 256). 11/29 이 판을 정본으로 채택했습니다. 공개 이름은 누적 학습 횟수를 따른 START m20900 입니다.
- 의미: 정본은 모든 목표를 통과했다는 뜻이 아니라 다음 보완의 기준 저장본이라는 뜻입니다. 진 칸도 문서에 함께 남겼습니다. 근거: [계보 8](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261129-lineage-8-canon-gamp3s2-m250.md)

<p align="center">
  <img src="docs/media/release-choice.png" width="820" alt="정본을 고른 근거와 진 칸. 저속 몸 굴림 각속도 rms 는 E2b 에서 채택 판으로 느린 전진 0.312 → 0.249, 느린 옆 0.382 → 0.312, 느린 회전 0.331 → 0.291 로 줄었다. 밀기 3.0 단 생존 (768 중) 은 s4 에서 채택 판으로 서 있기 541 → 612, 걷기 586 → 706. 상자 L3 끝까지 생존 (256 중) 은 E2b 에서 채택 판으로 GT 238 → 175, PRED 244 → 183 으로 졌다">
</p>
<p align="center"><sub>칸마다 비교 판이 다릅니다 (저속 · 상자는 E2b, 밀기는 s4). 출처: 계보 8 의 2 절 · 3 절 표. 그림 원본: docs/media/src/release_choice_fig.py</sub></p>

### 5. AME-2 를 공개 코드로 다시 세우고 Jetson 까지

- 문제: 9/24 ~ 10/7 직접 구현한 v1 ~ v14 는 12 종 험지를 처음부터 배우게 하자 네 발로 뛰는 걸음이 나왔고, 평지로 물러나 목표 도달 85.10 % 까지 갔습니다. mapper · student · 깊이 입력은 아직 없었습니다.
- 판단: 저자 공개 코드 (ame2_minimal) 의 이족 G1 teacher 를 Go2 로 옮겨 12 종 험지에서 다시 학습하고, student 가 센서로 추정한 지도로 teacher 를 따라 배우게 나눴습니다.
- 결과: teacher m30001 이 12 지형 × 10 단계에서 목표 도달 90.00 % 를 냈습니다. teacher 는 선속도와 정답 지도를 입력으로 받아 시뮬 전용이고, 이 teacher 로 증류한 student m20000 과 mapper 를 12/03 AME-2 를 품은 C++ 실행기, 깊이 · 지도 다리와 함께 Jetson 에 설치했습니다. 실행기 (ame2_ort.cpp) 에 고정한 sha 와 같은 파일이고, onnxruntime 1.18.1 과 1.23.2 의 출력 차이는 action 2.6e-6 이하였습니다. 다리는 지도를 초당 약 15 장 보냈습니다. mapper 의 PyTorch 대 ONNX 출력 확인은 계단에서 높이 차이 0.167 mm 로 기준 0.1 mm 를 넘었습니다. 몸에 명령을 보내 걷는 시험 (순정 → START → AME-2 전환, 한 걸음, STOP) 은 하지 못했습니다.
- 의미: 실기 보행은 START 로만 검증했습니다. 근거: [AME-2 경과 보고](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261007-ame2-go2-v1-v6.md)

### 6. 실기 떨림은 정책이 아니라 실행 쪽에서 잡았다

- 문제: 처음 실기에서 걸을 때 관절이 튀었습니다 (맨 위 GIF 첫 칸). 11/23 기록에는 START 와 순정 걸음 기록을 함께 돌릴 때 Jetson CPU 76 %, 정책 주기 최대 72 ms 가 남아 있습니다. 목표 주기는 20 ms (50 Hz) 입니다.
- 판단: 정책을 다시 학습하지 않고 Jetson 실행 쪽을 고쳤습니다. 11/23 START 동안 순정 기록을 쉬게 하고, MAXN 과 클록 고정, 기록 스레드 분리와 전용 코어를 넣었고, 실행기를 C++ 로 다시 만들기로 했습니다.
- 결과: 11/23 START C++ 실행기를 몸 명령 없이 24 분 돌린 측정에서 정책 주기 p99 20.1 ms, 30 ms 를 넘은 주기 1 번이었습니다. 12/03 AME-2 를 함께 올리자 깊이 다리가 CPU 를 먹어 p99 가 44.4 ms 로 늘었고, 실시간 우선순위 · 코어 고정 · BLAS 스레드 1 로 20.1 ms 로 되돌렸습니다 (다리 CPU 241 % → 54 %).
- 의미: 실기 걸음이 나쁠 때는 다시 학습하기 전에 실행 박자부터 잽니다. 근거: [Go2 X 저수준 실행 지도](https://github.com/foothold-project/foothold-lab/blob/main/web/assets/go2x/lowlevel-map.html) 13 · 14 절

### 7. 시뮬 · 앱 · 실기를 한 계약으로 묶었다

- 문제: 학습 코드 (PyTorch), Jetson 실행기 (onnxruntime C++), 앱 시뮬 (Node · 브라우저) 이 같은 정책을 다르게 읽을 수 있었습니다.
- 판단: 정책마다 입출력 이름 · 순서 · 관절 순서 · action scale · PD 이득을 적은 `contract.json` 과 시험 벡터, sha256 을 ONNX 와 한 묶음으로 냈습니다.
- 결과: 출력 차이와 파일 sha 를 숫자로 대조하고, 실행기는 sha 가 다른 파일을 읽지 않습니다 (위 절).
- 의미: 학습 쪽에서 고른 정본만 실기에 올라갑니다.

## 아쉬운 점과 다음 걸음

| 못 한 것 | 실패에서 얻은 것 | 다음 |
|---|---|---|
| AME-2 를 실기에서 걷게 하지 못했다. student m20000 · mapper 를 Jetson 에 올려 깊이 처리까지 돌렸지만, START 에서 AME-2 로 넘기는 연결과 실기 보행 검증이 남았고, mapper 출력 확인도 기준을 넘었다 (0.167 mm 대 0.1 mm). 다리가 코어 60 % 를 먹어 12/09 시연에서는 껐다 | teacher 와 student 를 나눈 구조는 시뮬에서 90.00 % 까지 확인했고, Jetson 에서 깊이 처리를 돌려 보니 코어 몫이 START 보행과 부딪힌다는 것을 봤다 | 모드 관리자에서 START → AME-2 전환을 잇고 매달기 시험부터 실기 검증 |
| 저속 걸음 보완을 끝내지 못했다. m20900 은 앞 저장본 m15500 보다 저속에서 아직 더 흔들리고, 느린 옆걸음 +0.1 의 추종 비는 0.460 (PRED · 잡음 켬) 이다 | 지형 학습이 저속 걸음을 흔든다는 것을 다섯 축 평가로 판마다 볼 수 있었다 | 저속 명령 구간을 지형 학습과 함께 지키는 단계를 따로 둔다 |
| 상자 L3 에서 정본이 앞 판보다 나빠졌다 (GT 238 → 175 / 256). 12/04 지형을 더 넣은 두 갈래 (2,000 회) 도 구멍 칸에서 정본보다 나빠 채택하지 않았다 | 지형을 넓히면 이미 되던 칸이 무너질 수 있어 정본과 같은 칸으로 비교해야 했다 | 지형을 넓힐 때 정본 칸 성적을 관문으로 건다 |
| 실기 계단 내리기에서 m20900 이 m15500 보다 무겁게, 두 뒷다리를 동시에 끌듯 내려온다 (실기 관찰) | 시뮬 성적이 나아진 판이 실기의 특정 동작에서는 나빠질 수 있다 | 계단 내리기 자세를 시뮬 평가 항목에 넣는다 |

## 정책 묶음 형식

저장소 안 `release/policies/<이름>/` 한 폴더가 정책 하나입니다 (Release 정본 파일과 같은 형식).

| 파일 | 무엇 |
|---|---|
| `<이름>_map_on.onnx` · `<이름>_map_off.onnx` | 복원 지도를 쓰는 판과 몸 감각만 쓰는 판 (START). AME-2 는 ONNX 하나 |
| `contract.json` | 입출력 이름 · 순서 · 관절 순서 · action scale · PD 이득 · 모델 sha |
| `CONTRACT.md` | 앞 판과 달라진 것만 적은 조건표 |
| `parity.json` | PyTorch 대 onnxruntime 최대 차이 |
| `test_vectors_*.json` · `.npz` | 평지 20 스텝 입력과 기대 출력 |
| `SHA256SUMS` | 파일마다 sha256 |

## 정책 받기

정본 파일은 Release [policies-1210](https://github.com/foothold-project/foothold-go2/releases/tag/policies-1210) 에 있습니다. 받은 뒤 `sha256sum -c SHA256SUMS.txt` 로 확인합니다.

| 정책 | 파일 | 쓰는 곳 |
|---|---|---|
| START 정본 m20900 (Gamp3s2 m250 raw · 누적 PPO 학습 20,900 회) | `start-F-Gamp3s2-m250_map_on.onnx` · `start-F-Gamp3s2-m250_map_off.onnx` · `start-m20500-contract.json` · `start-m20500-Gamp3s2-model_250.pt` | 실기 Jetson 실행기와 앱 서버 (8830). ONNX 둘의 sha256 이 8830 서버와 Jetson 실행기 (`ort_policy.cpp`) 에 고정한 값과 같습니다 |
| AME-2 teacher m30001 (X7C) | `ame2-m30001.onnx` · `ame2-m30001-contract.json` · `ame2-m30001-teacher-X7C-model_avg.pt` | 시뮬 전용. 앱 서버 simagent 에 고정한 sha256 과 같습니다 |
| AME-2 student m20000 · mapper | `ame2-m20000.onnx` · `ame2-m20000_mapper.onnx` · `ame2-m20000-contract.json` · `ame2-m20000-student-model_19999.pt` · `ame2-m20000-mapper_tu_jit.pt` | 실기 Jetson 에 설치 (12/03, 실행기 `ame2_ort.cpp` 고정 sha 와 같음). 실기 보행은 검증 전 |
| 확인용 | `SHA256SUMS.txt` | 파일 열두 개의 sha256 |

START 파일 두 개의 이름에 든 `m20500` (`start-m20500-contract.json` · `start-m20500-Gamp3s2-model_250.pt`) 은 legacy artifact ID 이며 누적 학습 횟수가 아닙니다. 두 파일은 START m20900 (Gamp3s2 m250 raw · 누적 PPO 학습 20,900 회 = E2b 20,650 회 + 250 회) 의 계약과 체크포인트입니다. 다운로드 링크와 `SHA256SUMS.txt` 를 그대로 쓰도록 파일 이름은 바꾸지 않았습니다.

저장소 안 `release/policies/` 폴더는 11/19 에 묶은 앞 저장본 (`start-m15500` · `ame2-m27001`) 입니다. 정본은 위 Release 이고, 아래 재현 명령은 형식을 보여 주려고 이 옛 묶음으로 돌립니다.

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

- 최종 발표 (12/10): [발표 덱 html](https://foothold-project.vercel.app/assets/final-deck-1210/deck.html) · [최종 보고서 (강화학습 실험 종합 보고서 PDF)](https://foothold-project.vercel.app/assets/deliverables/final-07-rl-experiment-report.pdf)
- MVP 종합보고서 (rsl_rl 기준): [PDF](https://foothold-project.vercel.app/assets/deliverables/mvp-submission.pdf) · [MVP 발표 덱](https://foothold-project.vercel.app/assets/mvp-deck/index.html)

## 감사

[Isaac Lab](https://github.com/isaac-sim/IsaacLab) · [rsl_rl](https://github.com/leggedrobotics/rsl_rl) (학습 틀과 출발점 정책), START · AME-2 논문 저자들 (보행 구조의 바탕), [Unitree Robotics](https://github.com/unitreerobotics) (Go2 와 SDK), 인공지능사관학교 7 기 운영진과 멘토께 감사드립니다.
