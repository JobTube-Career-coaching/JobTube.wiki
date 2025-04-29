# 🎓 잡튜브(JobTube): 유튜브와 공공데이터로 알아보는 똑똑한 취업 정보

> 📌 **JobTube**는 YouTube 영상, **워크넷(WORKNET)**, 그리고 다양한 **공공채용 데이터**를 분석하여  
> 구직자에게 **맞춤형 취업 정보**를 제공하는 스마트 웹 플랫폼입니다.  
>  
> AI 요약 기술을 활용해 영상 속 핵심 취업 정보를 빠르게 파악할 수 있으며,  
> 워크넷 채용공고를 실시간으로 수집·정리하여 **현재 채용 중인 공고를 직관적으로 탐색**할 수 있게 도와줍니다.  
>  
> 🎯 누구나 쉽고 빠르게 채용 트렌드, 직무 이해, 실질적 지원 정보까지 확인할 수 있는  
> **취업 준비 종합 도우미**이자, 개인 맞춤형 커리어 코칭 도구입니다.

---

## 🌐 시연 링크

<완성되면 추가예정>
👉 [잡튜브 시연 링크 바로가기](https://your-url.com)  


---

## 📚 Wiki Overview

본 Wiki는 JobTube 프로젝트에 대한 내용을 자세히 설명하며, 아래와 같이 주제별로 정리되어 있습니다:

### 🔗 Wiki 목차

| 번호 | 제목                                | 설명 |
|------|-------------------------------------|------|
| 1️⃣   | [프로젝트 개요 및 배경](https://github.com/JobTube-Career-coaching/JobTube/wiki/1.-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B0%9C%EC%9A%94-%EB%B0%8F-%EB%B0%B0%EA%B2%BD) | 프로젝트 개발 목적, 문제 정의, 기대 효과 소개 |
| 2️⃣   | [기술 스택 및 시스템 아키텍처](https://github.com/JobTube-Career-coaching/JobTube/wiki/2.-%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D-%EB%B0%8F-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98) | 사용한 기술, 시스템 구성 및 아키텍처 설명 |
| 3️⃣   | [핵심 기능 설명 및 화면 구성](https://github.com/JobTube-Career-coaching/JobTube/wiki/3.-%ED%95%B5%EC%8B%AC-%EA%B8%B0%EB%8A%A5-%EC%84%A4%EB%AA%85-%EB%B0%8F-%ED%99%94%EB%A9%B4-%EA%B5%AC%EC%84%B1) | 주요 기능 설명 및 UI/UX 화면 캡처 포함 |
| 4️⃣   | [창업 플랜 및 비즈니스 모델](https://github.com/JobTube-Career-coaching/JobTube/wiki/4.-%EC%B0%BD%EC%97%85-%ED%94%8C%EB%9E%9C-%EB%B0%8F-%EB%B9%84%EC%A6%88%EB%8B%88%EC%8A%A4-%EB%AA%A8%EB%8D%B8) | 비즈니스 모델, 수익 구조, 성장 전략 등 |
| 5️⃣   | [개발 프로세스 및 기여 내역](https://github.com/JobTube-Career-coaching/JobTube/wiki/5.-%EA%B0%9C%EB%B0%9C-%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4-%EB%B0%8F-%EA%B8%B0%EC%97%AC-%EB%82%B4%EC%97%AD) | 팀원별 역할, 개발 일정 및 회고 내용 정리 |

---

## 🧭 프로젝트 한눈에 보기

- **📍 주제**: 유튜브 + 공공데이터 기반 취업 정보 제공 플랫폼  
- **👥 팀원**: 총 5명 (프론트엔드, 백엔드)  
- **🛠️ 기술 스택**: React, FastAPI, MongoDB, OpenAI API 등  
- **🔍 주요 기능**:
  - 🎥 **YouTube 취업 관련 영상 수집 및 AI 요약**
  - 📑 **워크넷 채용공고 실시간 크롤링 및 필터링**
  - 🔎 **키워드 기반 공고 검색 및 직무별 추천**
  - 📈 **데이터 기반 직무 트렌드 및 인기 키워드 시각화**


---



## 🗂️ Repositories 바로가기

- [📂   Front-end Repository](https://github.com/JobTube-Career-coaching/Front-end)
- [📂   Back-end Repository](https://github.com/JobTube-Career-coaching/Back-end)
- [📂   JobTube Repository](https://github.com/JobTube-Career-coaching/JobTube)



---


## 🛠️ 프로그램 실행 방법

JobTube를 실행하는 방법은 두 가지입니다:

1. **JobTube Repository 통째로 다운로드**
2. 또는 **Front-end**와 **Back-end** 각각 개별 다운로드

**JobTube 레포지토리**에는 Front-end와 Back-end 모두 포함되어 있어, 이 레포만 받아도 됩니다.

---

### 1️⃣ 백엔드 실행 (Back-end)

1. 터미널을 열고 백엔드 디렉토리로 이동합니다.
2. 다음 명령어를 입력하여 FastAPI 서버를 실행합니다:

    ```bash
    uvicorn main:app --reload
    ```

> ✅ 참고: `main.py`를 기준으로 FastAPI 서버가 실행됩니다.

---

### 2️⃣ 프론트엔드 실행 (Front-end)

1. 터미널을 열고 프론트엔드 디렉토리로 이동합니다.
2. **처음 실행 시** 다음 명령어를 입력하여 패키지를 설치합니다:

    ```bash
    npm install
    ```

3. 설치가 완료된 후, 또는 다음부터는 아래 명령어로 실행합니다:

    ```bash
    npm start
    ```

> ✅ 참고: `npm install`은 최초 한 번만 필요하며, 이후에는 `npm start`만 입력하면 됩니다.

---

### ⚡ 주의사항

- 현재 프로젝트는 일부 API 키가 **Secret 처리**되어 있습니다.  
  따라서 프로그램 구조 자체는 문제 없이 실행되지만,  
  **API 호출 기능(예: YouTube 데이터 요청 등)** 은 동작하지 않을 수 있습니다.

---




## 💡 주요 활용 시나리오

1. **키워드 입력**  
   → 사용자가 '백엔드 개발자', '마케팅 인턴' 등 관심 직무 입력  
2. **영상 콘텐츠 요약 확인**  
   → 유튜브 영상 핵심 요약 제공 + AI 추천 콘텐츠  
3. **채용공고 열람 및 조건 필터링**  
   → 직무, 지역, 학력 등 조건 필터로 맞춤 공고 확인  
4. **취업 트렌드 파악 및 직무 정보 수집**  
   → 직무별 영상+데이터 분석으로 정보 획득  

---

## 🚀 향후 발전 방향

- 📱 모바일 반응형 개선 및 앱 개발
- 🤖 요약 정확도 향상을 위한 고도화된 AI 모델 적용
- 💼 기업별 맞춤 채용 리포트 제공 기능 확장
- 🌍 공공데이터 외 민간 취업 플랫폼 연동 확대 (잡코리아, 사람인 등)

---

> 🛠️ 본 Wiki는 GitHub Wiki 기반으로 지속적으로 업데이트됩니다.  
> 사용성과 가치를 높이기 위한 개선 제안은 언제든지 환영합니다!
