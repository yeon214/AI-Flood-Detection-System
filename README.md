<div align="center">

# AI-Based Flood Detection & Road Safety System

![Status](https://img.shields.io/badge/STATUS-COMPLETED-263746?style=flat-square)
![Project](https://img.shields.io/badge/CAPSTONE-DESIGN-526D82?style=flat-square)
![Award](https://img.shields.io/badge/GRAND%20PRIZE-2%20AWARDS-526D82?style=flat-square)

<sub>2026 · Team Project · Dong-Eui University</sub>

</div>

<br>

## 01. OVERVIEW

AI 영상 분석을 활용하여 지하차도의 침수 위험도를 실시간으로 판단하고, 자동 경보 및 LLM 기반 보고서를 제공하는 도로 안전 관리 시스템입니다.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./테스트베드.jpg" width="100%" alt="Physical Testbed">
    </td>
    <td width="50%" align="center">
      <img src="./실시간 대시보드.jpg" width="100%" alt="Monitoring Dashboard">
    </td>
  </tr>
  <tr>
    <td align="center"><b>Physical Testbed</b></td>
    <td align="center"><b>Monitoring Dashboard</b></td>
  </tr>
</table>

<br>

## 02. TECH STACK

![Python](https://img.shields.io/badge/Python-526D82?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-526D82?style=flat-square&logo=opencv&logoColor=white)
![YOLOv8n](https://img.shields.io/badge/YOLOv8n-526D82?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-526D82?style=flat-square&logo=ollama&logoColor=white)
![React](https://img.shields.io/badge/React-526D82?style=flat-square&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-526D82?style=flat-square&logo=vite&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-526D82?style=flat-square&logo=leaflet&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-526D82?style=flat-square&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-526D82?style=flat-square&logo=mysql&logoColor=white)
![Azure](https://img.shields.io/badge/Microsoft%20Azure-526D82?style=flat-square)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-526D82?style=flat-square&logo=raspberrypi&logoColor=white)
![Roboflow](https://img.shields.io/badge/Roboflow-526D82?style=flat-square&logo=roboflow&logoColor=white)

<br>

## 03. MY CONTRIBUTIONS

- **Frontend** — 통합 관제 대시보드 기능 구현 및 UI/UX 개선
- **LLM** — 자동 보고서 생성 기능 구현 및 성능 최적화
- **AI** — 영상 분석 실험, 학습 데이터 구축 및 모델 학습
- **Validation** — 테스트베드 구축 및 시스템 검증

<br>

## 04. RESULTS

| Performance | Result |
|---|---|
| AI 위험도 판단 일치율 | **80%** (48/60) |
| LLM 보고서 생성 시간 | **38.78초 → 14.32초** |
| LLM 보고서 생성 시간 단축률 | **63.1%** |

<sub>수조 기반 테스트베드 및 자체 개발 환경에서 측정한 실험 결과입니다. 실제 도로 환경에서 검증한 성능으로 해석하지 않습니다.</sub>

### Awards

- 🏆 **2026 교내 캡스톤디자인 경진대회 최우수상** — [View Award Certificate](./capstone-award-2026-public.pdf)
- 🏆 **2026 교내 콜라보 프로젝트 경진대회 최우수상** — [View Award Certificate](./collaboration-2026-public.pdf)

<br>

## 05. TECHNICAL DETAILS

<details>
<summary><b>System Architecture</b></summary>

<br>

```mermaid
flowchart TD
    A[Camera / Raspberry Pi] --> B[Azure AI Server]
    B --> C[YOLOv8n]
    B --> D[OpenCV]
    C --> E[Hybrid Risk Assessment]
    D --> E
    E --> F[Spring Boot]
    F --> G[MySQL]
    F --> H[React / Leaflet]
    F --> I[Ollama / Qwen3]
    F --> J[Email Alert]

    classDef main fill:#263746,stroke:#526D82,color:#FFFFFF
    classDef sub fill:#526D82,stroke:#9DB2BF,color:#FFFFFF
    class A,B,E,F main
    class C,D,G,H,I,J sub
```

시스템의 논리적 처리 흐름을 나타낸 구성도입니다.

### Key Features

- YOLO와 OpenCV 기반 하이브리드 침수 감지
- 연속 촬영 이미지 기반 위험 단계 확정
- 실시간 침수 위험도 및 수위 모니터링
- Leaflet 기반 시설 위치 시각화
- 위험 단계 변경 시 경보 및 이메일 발송
- LLM 기반 자동 보고서 생성
- 관리자 로그인 및 인증 실패 처리

</details>

<details>
<summary><b>Development Process</b></summary>

<br>

| 단계 | 구현 방식 | 변경 배경 |
|---|---|---|
| 1차 | 물리 센서 + 카메라 | 센서 오작동 및 신뢰성 문제 |
| 2차 | OpenCV + Random Forest | 촬영 환경에 따른 수위 판단 성능 저하 |
| 3차 | YOLO Detect | 기준 도형 검출을 활용한 위험도 판단 |
| 최종 | YOLO Detect + OpenCV | 두 감지 결과의 교차 검증을 통한 신뢰성 향상 |

</details>

<details>
<summary><b>Detailed Contributions</b></summary>

<br>

### Frontend Development

- React 기반 통합 관제 대시보드 기능 구현 및 UI/UX 개선
- Leaflet 기반 지도 및 시설 위치 표시
- 시설별 침수 위험도 및 수위 시각화
- 경보 이력 조회 화면 구현
- 관리자 로그인 및 인증 실패 처리

### LLM & Report Automation

- Ollama 및 Qwen3:1.7b 기반 로컬 LLM 환경 구축
- JSON 입력 데이터 구조 및 프롬프트 설계
- 자동 보고서 생성 기능 구현
- 보고서 생성 시간 최적화

### AI Research & Development

- OpenCV 기반 수면 경계 검출 실험
- Random Forest 기반 침수 위험도 분류 실험
- YOLO 학습 데이터 수집 및 객체 라벨링
- YOLO 모델 학습 참여

### Testbed & System Validation

- 수조 및 자동차 모형 실험 환경 구축
- 일반 카메라와 적외선 카메라 비교 실험
- IR LED 촬영 환경 실험
- 영상 프레임 수집 및 학습 데이터 구축
- 최종 시스템 테스트 및 검증

</details>

<details>
<summary><b>Evaluation & Limitations</b></summary>

<br>

### Dataset

| 구분 | 이미지 수 | 비율 |
|---|---:|---:|
| Training | 180 | 60% |
| Validation | 60 | 20% |
| Test | 60 | 20% |
| Total | 300 | 100% |

### Limitations & Future Work

본 프로젝트는 수조 기반 테스트베드에서 검증한 프로토타입입니다.

- 실제 터널 및 지하차도 환경의 영상 데이터 확보
- 다양한 조명 및 촬영 각도에서의 성능 검증
- 학습 데이터 다양성 확보 및 모델 성능 개선
- 수위 측정 정밀도 및 위험도 판단 신뢰성 향상

</details>

<details>
<summary><b>Additional Activities</b></summary>

<br>

- 2026 모두의 창업 2차 — 1R 진출, 2R 미진출
- 창업 멘토링 참여 및 사업계획서 제출

</details>

<br>

---

<sub>본 저장소는 캡스톤디자인 팀 프로젝트에서 직접 담당한 기능의 소스코드 및 개발 기록을 정리한 개인 저장소입니다.</sub>
