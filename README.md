<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=b897ff&height=160&section=header&text=KeonSoon%20Park&fontSize=40&fontColor=ffffff" />

### Backend Developer

안녕하세요. **백엔드 개발자로 성장하고 있는 박건순입니다.**

Node.js와 FastAPI를 활용한 서버 개발 경험을 바탕으로
**API 설계, 데이터 처리, 데이터베이스, 서버 구조와 성능 개선**에 관심을 가지고 공부하고 있습니다.

기능을 단순히 구현하는 것에서 끝나지 않고,
**왜 문제가 발생했는지 분석하고 더 나은 구조를 고민하는 개발자**를 목표로 하고 있습니다.

</div>

---

## 🛠 Tech Stack

### Languages

<p>
<img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">
</p>

### Backend

<p>
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white">
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white">
<img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white">
</p>

### Database

<p>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
<img src="https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white">
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white">
</p>

### Infra & Tools

<p>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white">
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white">
</p>

---

# 🚀 Featured Projects

## 🔎 MarkCloud

> **FastAPI 기반 상표 데이터 검색 API**

🔗 https://github.com/keonsoonpark4798/mark-cloud

**Tech Stack**

`Python` `FastAPI` `RapidFuzz`

### What I did

* 상표명 기반 검색 API 구현
* 상품 코드 및 상품명 검색 기능 구현
* 부분 일치 및 유사도 기반 검색 지원
* Pagination을 통한 검색 결과 처리
* 입력 데이터 정규화를 통한 검색 정확도 개선
* 대량 데이터 환경을 고려한 데이터 로딩 구조 설계

### Problem Solving

상품 코드가 `9`, `09`처럼 서로 다른 형식으로 입력되면서
동일한 코드임에도 검색 결과가 달라지는 문제가 있었습니다.

입력 값을 동일한 형식으로 정규화하여 검색하도록 개선해
사용자의 입력 형식과 관계없이 동일한 결과를 반환하도록 수정했습니다.

또한 요청마다 데이터 파일을 읽을 경우 발생할 수 있는 Disk I/O 비용을 줄이기 위해
서버 실행 시 데이터를 메모리에 로딩하고 재사용하도록 구조를 개선했습니다.

---

## 🏢 Groupware Vacation Management

> **FastAPI 기반 그룹웨어 휴가 관리 기능 개발**

**Tech Stack**

`Python` `FastAPI` `SQLAlchemy` `MariaDB` `React`

### What I did

* 휴가 신청 / 수정 / 취소 API 구현
* 관리자 승인 / 반려 기능 구현
* 사용자별 잔여 휴가 조회
* 휴가 상태별 목록 조회
* Pagination 및 월별 데이터 조회
* 사용자 권한에 따른 API 접근 처리
* SQLAlchemy를 활용한 데이터 조회 및 관계 처리

### Experience

단순 CRUD뿐만 아니라
**사용자 권한, 휴가 상태, 날짜 범위 등 여러 조건이 결합된 비즈니스 로직**을 구현했습니다.

API와 데이터베이스를 연결하는 과정에서 발생한
JOIN, Foreign Key, Enum 및 요청 검증 문제를 해결하며
백엔드 개발의 전체 흐름을 경험했습니다.

---

## 🌐 Real-time Server Project

> **Node.js 기반 실시간 서버 프로젝트**

**Tech Stack**

`Node.js` `JavaScript` `Redis` `MySQL` `WebSocket`

### What I learned

* WebSocket 기반 실시간 통신
* 서버와 클라이언트 상태 동기화
* Redis를 활용한 상태 관리
* 비동기 로직 및 이벤트 처리
* 서버 타이머 오차 문제 분석 및 개선

실시간 서버를 구현하면서
네트워크 환경에서는 단순한 기능 구현뿐만 아니라
**서버 상태의 일관성과 실행 시점 관리가 중요하다는 점**을 경험했습니다.

---

# 📚 Algorithm & Problem Solving

현재 **Java를 사용하여 알고리즘과 자료구조를 공부하고 있습니다.**

🔗 https://github.com/keonsoonpark4798/answer

### Studying

`DFS / BFS`
`Backtracking`
`Graph`
`MST`
`Simulation`
`Dynamic Programming`

문제를 해결하는 것뿐만 아니라

* 시간 복잡도
* 메모리 사용량
* 불필요한 탐색 제거
* 적절한 자료구조 선택

을 함께 고려하는 습관을 기르고 있습니다.

---

# 🌱 Currently Learning

### Backend

* REST API Design
* Database Design
* Authentication & Authorization
* Server Architecture
* Performance Optimization

### Computer Science

* Data Structure & Algorithm
* Network
* Operating System
* Database

### Currently

* Java 기반 알고리즘 문제 해결
* SSAFY Backend / AI 과정 학습
* 백엔드 개발 역량 강화

---

# 🎯 Goal

> **기능을 구현하는 것을 넘어, 문제의 원인과 설계 이유를 설명할 수 있는 백엔드 개발자**

새로운 기술을 사용하는 것보다
**왜 이 기술과 구조를 선택했는지 이해하는 것**을 중요하게 생각합니다.

문제를 발견하면 원인을 분석하고,
성능과 유지보수성을 고려하여 더 나은 방법을 찾는 개발자로 성장하고 있습니다.

---

<div align="center">

### 📫 Contact

<a href="https://github.com/keonsoonpark4798">
<img src="https://img.shields.io/badge/GitHub-keonsoonpark4798-181717?style=for-the-badge&logo=github&logoColor=white">
</a>

<br><br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=b897ff&height=100&section=footer" />

</div>
