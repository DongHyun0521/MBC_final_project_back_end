# 🏥 스마트 병원 주차 · EV 충전 통합 플랫폼 — 백엔드

> KDT 선도기업형 훈련과정 **[에스트래픽] 스마트 모빌리티 DX Academy** 최종 프로젝트 (2026.02 ~ 2026.05, 4인 팀)

병원을 찾는 차량이 **입차하는 순간부터 주차 · 전기차 충전 · 진료 연동 정산 · 출차**까지 사람의 개입 없이 처리되도록 만든 통합 플랫폼의 Spring Boot 백엔드입니다.
번호판 인식, 주차 수요 예측, 충전기 예지보전 등 Python AI 서버들을 하나의 서비스로 묶는 허브 역할을 합니다.

---

## 📌 주요 기능

| 영역 | 내용 |
|---|---|
| **입·출차 자동화** | 카메라 이미지를 번호판 인식 AI 서버로 보내 차량번호 · 국가 · 전기차 여부를 받아 입차 기록 생성, 중복 입차 차단 |
| **주차 자리 자동 배정** | 한국 전기차는 충전기 자리 우선 배정(만석 시 일반 자리로 폴백), 1층부터 채우고 같은 층에서는 맨해튼 거리 최단 자리 선택 |
| **주차 수요 예측 대시보드** | 30분마다 기상청 · 에어코리아 공공데이터 API와 진료 예약 현황을 모아 예측 AI 서버를 호출하고 결과를 저장 (초단기 · 단기 · 중기) |
| **EV 충전 · 예지보전** | 충전기 상태 · 로그 조회, 충전 차량 번호판 확인, 예지보전 서버 연동으로 고장 예측 |
| **진료 예약 연동** | 진료과 · 의사 일정 조회, 예약/취소/완료, 1분 주기 스케줄러로 미방문(No-show) 자동 처리 |
| **정산 · 영수증** | 주차 요금 + 충전 요금 정산 서버 연동, NFC 카드 리더 연동 |
| **회원 · 관리자** | 회원가입/로그인, 차량 등록, 고객의 소리(VOC) · 공지 · FAQ · 건강 이야기 관리, 30일 지난 삭제 VOC 자동 영구 삭제 |

---

## 🏗 시스템 구성

```
 [카메라 / 키오스크 / 웹(Vue)]
              │
              ▼
   ┌──────────────────────┐        ┌───────────────────────────────┐
   │  Spring Boot 백엔드   │──────▶│ 번호판 인식 AI 서버 (FastAPI :8001) │
   │  (이 저장소)          │──────▶│ 주차 수요 예측 서버 (FastAPI :8002) │
   │                      │──────▶│ EV 예지보전 서버 (FastAPI)          │
   │                      │──────▶│ 정산 · EV 충전 서버 (FastAPI :8004) │
   └──────────┬───────────┘        └───────────────────────────────┘
              │                       ▲
              ▼                       │ 기상청 · 에어코리아 · 공휴일 공공데이터 API
        PostgreSQL (MyBatis)
```

- 번호판 인식 서버: [MBC_final_project_license_plates_recognition](https://github.com/DongHyun0521/MBC_final_project_license_plates_recognition)
- 주차 수요 예측 서버: [MBC_final_project_parking_prediction](https://github.com/DongHyun0521/MBC_final_project_parking_prediction)

---

## 🛠 기술 스택

- **Language / Framework**: Java 17, Spring Boot 3, Spring Scheduler
- **Persistence**: MyBatis, PostgreSQL
- **연동**: RestTemplate (FastAPI 서버 연동), 공공데이터포털 Open API
- **기타**: Lombok, Maven

---

## 🗂 데이터베이스

회원 · 차량 · 진료(부서/의료진/예약) · 주차(로그/자리/예측) · EV 충전(충전기/충전 로그/센서 로그/예측 결과/이슈/점검) · 정산(영수증/결제수단) · 게시판(VOC/공지/FAQ/건강 이야기) 등 **23개 테이블**로 구성했습니다.

![ERD](documents/ERD/MBC_final_project_v7_4.png)

---

## 👥 팀원 및 역할

| 이름 | 역할 |
|---|---|
| **임동현 (팀장)** | 번호판 인식 AI, 주차 수요 예측 AI, 백엔드 통합 및 AI 서버 연동 |
| 송원호 | EV 충전기 예지보전 |
| 오창석 | 차량 객체 추적 |
| 임소리 | 자동 결제 |

---

## 📁 폴더 구조

```
src/main/java/com/mbc/fin1
 ├─ controller   # REST API (회원, 진료, 주차, EV, 정산, 관리자)
 ├─ service      # 비즈니스 로직 + AI 서버 연동
 ├─ dao / dto
 ├─ config       # RestTemplate 설정
 └─ MyScheduler  # 예측 · 미방문 처리 · VOC 정리 스케줄러
src/main/java/sqls  # MyBatis 매퍼 XML, 테이블 생성 SQL
documents/ERD       # ERD 버전별 이미지
```

---

## ▶ 실행 방법

1. PostgreSQL에 `src/main/java/sqls/mbcFinalProject1.sql`로 테이블 생성
2. `src/main/resources/application.properties` 작성 (저장소에는 포함하지 않음)
   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/<DB명>
   spring.datasource.username=<계정>
   spring.datasource.password=<비밀번호>
   fastapi.license-plate.base-url=http://localhost:8001
   fastapi.parking-prediction.base-url=http://localhost:8002
   fastapi.payment.base-url=http://localhost:8004
   fastapi.predictive-maintenance.base-url=<예지보전 서버 주소>
   app.upload.dir=<입차 이미지 저장 경로>
   openapi.key=<공공데이터포털 서비스 키>
   ```
3. 연동할 Python AI 서버들을 먼저 실행한 뒤
   ```bash
   ./mvnw spring-boot:run
   ```
