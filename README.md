# Shoply

Spring Boot 기반의 오픈마켓 웹 애플리케이션입니다.  
사용자 쇼핑 기능과 관리자 운영 기능을 함께 제공하는 커머스 서비스입니다.

- [체험판 열기](https://shoply-demo.alswnstl23.workers.dev) (가입 없이 바로 사용, 상품과 주문은 예시이며 실제 결제 없음)
- [시연 영상 보기](https://www.youtube.com/watch?v=AlNPJQY9OeU)


## 프로젝트 개요

- 프로젝트명: Shoply
- 개발 형태: 팀 프로젝트
- 개발 기간: 2025.09 ~ 2025.10
- 담당 역할: 상품 · 장바구니 · 주문 화면 (Backend · View)


## 기술 스택

### Backend
- Java
- Spring Boot
- Spring MVC
- Spring Security

### Frontend / View
- Thymeleaf
- HTML
- CSS
- JavaScript

### Database / Persistence
- Oracle Database
- JPA
- MyBatis

### Build / Infra
- Gradle
- AWS
- GitHub Actions


## 주요 기능

### 사용자 기능

- 회원가입 / 로그인
- 소셜 로그인
- 상품 목록 및 상세 조회
- 상품 검색
- 장바구니
- 주문 및 주문 완료
- 마이페이지
- 고객센터

### 관리자 기능

- 관리자 메인 대시보드
- 주문 관리
- 상품 관리
- 회원 관리
- 쿠폰 관리
- 고객센터 관리
- 기본 정보 / 배너 / 카테고리 / 정책 / 버전 관리


## 담당 역할 및 구현 기능

### 1. 상품

- 상품 목록, 상세, 검색 화면 구현
- 상품 옵션과 상품정보 제공고시 DB 연결

### 2. 장바구니

- 장바구니 화면 구현
- 헤더에 담긴 상품 개수 표시

### 3. 주문

- 주문 및 주문 완료 화면 구현
- 쿠폰 사용처와 최소 주문 금액 확인 후 적용


## 배포

본 프로젝트는 AWS 환경에 배포하여 운영했습니다.  
현재는 AWS 프리티어 기간 만료로 서버 운영을 종료한 상태입니다.

- 배포 환경: AWS
- CI/CD: GitHub Actions
- 빌드 도구: Gradle
- 서버 상태: 운영 종료
- 체험판: https://shoply-demo.alswnstl23.workers.dev

체험판은 서버 없이 브라우저에서 예시 데이터로 동작합니다. 상품 사진과 휴대폰용 화면은 체험판에만 추가했으며, 체험판용 코드는 이 저장소에 포함하지 않았습니다.
