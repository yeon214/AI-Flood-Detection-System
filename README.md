
# AI-Based Flood Detection & Road Safety System

![Status](https://img.shields.io/badge/Status-In%20Progress-F4B942?style=flat-square)
![Capstone](https://img.shields.io/badge/Capstone-Team%20Project-7868E6?style=flat-square)
![Award](https://img.shields.io/badge/Award-Grand%20Prize-D4A017?style=flat-square)

AI 비전 기술을 활용하여 터널·지하차도의 침수 위험도를 실시간으로 판단하고, 위험 상황에 대응하기 위한 지능형 도로 안전 관리 시스템입니다.

카메라 기반 비접촉식 침수 감지, 단계별 위험도 판단, 실시간 모니터링 대시보드 및 LLM 기반 자동 보고서 생성 기능을 구현하였으며, 현재 침수 감지의 정확도와 신뢰성을 높이기 위한 추가 개발을 진행하고 있습니다.

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-7868E6?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-333333?style=flat-square&logo=ollama&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)

---

## Development Process

침수 감지의 정확도와 신뢰성을 개선하기 위해 실험 및 멘토링 결과를 바탕으로 구현 방식을 지속적으로 개선하고 있습니다.

| 단계 | 구현 방식 | 변경 배경 |
|---|---|---|
| 1차 | 물리 센서 + 카메라 | 물리 센서의 반복적인 오작동 및 신뢰성 문제 |
| 2차 | OpenCV + Random Forest | 촬영 각도 및 환경 변화에 따른 수위 판단 성능 저하 |
| 3차 | YOLO Detect | 기준 도형의 검출 여부를 활용한 침수 위험도 판단 |
| 4차 (현재) | YOLO Detect + OpenCV | 객체 훼손 및 오판단 가능성을 고려한 이중 검증 방식 개발 |

---

## My Contributions

### Completed

- **테스트베드 구축 및 영상 데이터 수집**
  - 침수 감지 실험용 수조 및 자동차 모형 환경 구축
  - 일반 카메라와 적외선 카메라 비교 및 IR LED 촬영 환경 실험
  - OpenCV 기반 영상 프레임 수집 및 학습 데이터 구축

- **Computer Vision & AI**
  - OpenCV 기반 수면 경계 검출 및 픽셀 차이를 활용한 수위 측정 실험
  - 영상 특징 추출 및 Random Forest 기반 침수 위험도 분류 실험
  - YOLO Detect 학습용 이미지 수집, 객체 라벨링 및 모델 학습
  - 수조 내부 기준 도형을 활용한 침수 위험도 판단 모델 적용

- **LLM 자동 보고서 생성**
  - Ollama 및 Qwen3:1.7b 기반 로컬 LLM 보고서 생성 기능 구현
  - 침수 위험도 및 경보 이력 기반 JSON 입력 구조와 프롬프트 설계
  - 보고서 생성 시간 최적화 및 출력 형식 개선

  | 초기 생성 시간 | 최적화 후 | 시간 단축률 |
  |---|---|---|
  | 38.78초 | 14.32초 | 약 63.1% |

  ※ 자체 개발 환경에서의 실험 측정 결과

- **Frontend Development**
  - 관리자 로그인 화면 설계 및 구현
  - 인증 실패 및 세션 만료 처리
  - React 기반 실시간 모니터링 대시보드 UI 개선
  - 시설별 침수 위험도, 경보 이력 및 수위 시각화 구현

### In Progress

- **YOLO Detect + OpenCV 기반 하이브리드 침수 감지 방식 개발**
  - 객체 훼손 및 오판단 가능성을 고려한 이중 검증 구조 설계
  - 수조 한쪽 벽면에는 기준 도형, 반대쪽 벽면에는 세로 기준선 배치
  - 물과 접촉하면 흰색에서 투명하게 변하는 물감 활용
  - YOLO Detect를 활용한 기준 도형 검출 및 침수 단계 판단
  - OpenCV를 활용한 세로 기준선의 가시 길이 측정 및 수위 추정
  - 두 분석 결과의 교차 검증을 통한 침수 감지 신뢰성 향상

- **시스템 성능 개선 및 검증**
  - 하이브리드 감지 방식 구현 및 학습 데이터 추가 구축
  - 다양한 수위 및 촬영 환경에서의 감지 성능 검증
  - 캡스톤 경진대회 본선 발표 및 시스템 시연 준비

---

## 🏆 Competitions

| Competition | Status |
|---|---|
| 2026 모두의 창업 2차 | 1R 진출 · 참가 중 |
| 교내 콜라보 경진대회 | 🏆 최우수상 수상 |
| 교내 캡스톤 경진대회 | 본선 진출 · 발표 및 시연 예정 |

---

## Repository Information

본 저장소는 캡스톤디자인 팀 프로젝트에서 **직접 담당한 기능의 소스코드와 개발 기록**을 정리하기 위한 개인 저장소입니다.

프로젝트 진행에 따라 구현 코드 및 개발 내용을 지속적으로 업데이트할 예정입니다.
