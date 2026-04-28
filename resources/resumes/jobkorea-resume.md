# 이력서 / Resume — Nabiev Azamat

---

## 자기소개 / Introduction

**한국 동아대학교 졸업, 4년차 풀스택 개발자**입니다. 한국·우즈베키스탄·러시아·터키 4개국 대상 B2B 웹 플랫폼을 엔드투엔드로 설계·운영했으며, **Next.js / NestJS / PostgreSQL** 기반 실시간 시스템, Socket.io 메시징, JWT + RBAC 인증, Docker 무중단 배포까지 전 과정을 담당했습니다. 현재 **D-10 구직비자 소지 (만료일: 2027.03.25)**, 즉시 입사 가능하며 취업 확정 시 E-7 비자 전환 가능합니다.

---

## 기본 정보 / Personal Information

|                        |                                                          |
| ---------------------- | -------------------------------------------------------- |
| **이름 / Name**        | Nabiev Azamat                                            |
| **생년 / Birth Year**  | 2003년 (만 22세 / Age 22)                                |
| **국적 / Nationality** | 우즈베키스탄 / Uzbekistan                                |
| **비자 / Visa**        | **D-10 구직비자** (만료일: 2027.03.25)                   |
| **휴대폰 / Phone**     | 010-5889-2707                                            |
| **이메일 / Email**     | alexnabiyev5@gmail.com                                   |
| **GitHub**             | [github.com/Ali747711](https://github.com/Ali747711)     |
| **LinkedIn**           | [linkedin.com/in/nabiev](https://linkedin.com/in/nabiev) |
| **주소 / Location**    | 서울 강남구 / Gangnam-gu, Seoul                          |

---

## 기술 스택 / Skills

- **Frontend (상급 / Advanced)** — React, Next.js (App Router), TypeScript, TailwindCSS, Zustand, TanStack Query, React Hook Form + Zod, Framer Motion
- **Backend (상급 / Advanced)** — Node.js, NestJS, Express, REST API, Socket.io (WebSocket), Prisma, TypeORM, JWT / OAuth2, Rate Limiting
- **Database (중급 / Intermediate)** — PostgreSQL, MongoDB, MySQL, Redis (Upstash)
- **DevOps & Cloud (중급 / Intermediate)** — Docker, Nginx, PM2, AWS (EC2, S3), Cloudinary, GitHub Actions, Linux 서버 운영 / Server Ops
- **기타 / Others (기초~중급)** — Java, Spring Boot, React Native, Firebase, n8n, OpenAI API, LangChain

---

## 학력 / Education

**동아대학교 / Dong-A University** (부산 / Busan) — 경영학 학사 / B.A. in Business Management
`2022.03 – 2025.12` | 졸업 / Graduated | GPA: **3.9 / 4.5**
한국 내 4년제 대학 졸업 / Graduated from a 4-year Korean university

---

## 경력 / Work Experience

**총 3년 7개월 / Total: 3 years 7 months**

### Silk Road Professionals — IT 팀원 / IT Team Member

`2024.01 – 2025.12` | 2년 / 2 years

**4개국(한국·우즈베키스탄·러시아·터키) 컨설팅 고객**을 대상으로 클라이언트 온보딩, 문서 관리, 프로젝트 추적 기능을 갖춘 핵심 웹 플랫폼을 구축·운영했습니다.
Built and operated a core web platform for consulting clients across **4 countries (Korea, Uzbekistan, Russia, Turkey)**, featuring client onboarding, document management, and project tracking.

- **[문제]** 고객 대시보드 초기 로딩이 3.2초로 느려 이탈률이 높았음 → **[해결]** Next.js SSR 전환, 이미지 Lazy Loading, Upstash Redis API 응답 캐싱 적용 → **[성과] 페이지 로드 시간 40% 단축 (3.2s → 1.9s)**
  Reduced initial dashboard load from 3.2s to 1.9s (**40% faster**) by migrating to Next.js SSR, adding image lazy loading, and caching API responses with Upstash Redis
- **[문제]** 컨설턴트-고객 간 이메일 기반 소통으로 평균 응답이 6시간 이상 지연 → **[해결]** Socket.io 기반 실시간 메시징 시스템 구축 (읽음 확인, 타이핑 인디케이터 포함) → **[성과] 평균 응답 시간 10분 이하로 단축**
  Built a real-time messaging system with Socket.io (read receipts, typing indicators) — reduced consultant-client response time from 6+ hours to under 10 minutes
- React / Next.js / TypeScript 기반 **15+ 페이지의 역할 기반(RBAC) 클라이언트 관리 대시보드** 설계 (고객·컨설턴트·관리자 뷰)
  Designed a 15+ page role-based client management dashboard (client / consultant / admin views) with React, Next.js, TypeScript
- **NestJS + PostgreSQL** 기반 **40+ RESTful API 엔드포인트** 구현 (문서 업로드, 진행률 추적, 결제 모듈 포함)
  Implemented 40+ RESTful API endpoints on NestJS + PostgreSQL (document upload, progress tracking, payment module)
- **JWT + Refresh Token 로테이션**, 4단계 RBAC, 세션 관리 시스템 구현 및 **Upstash Redis Rate Limiting**으로 API 남용 방지
  Implemented JWT + Refresh Token rotation, 4-level RBAC, and Upstash Redis rate limiting
- **Docker 멀티스테이지 빌드 + Nginx 리버스 프록시 + PM2**를 활용한 무중단 배포 파이프라인 구성, Cloudinary 연동
  Set up zero-downtime deployment (Docker multi-stage / Nginx / PM2) and integrated Cloudinary for document handling

**주요직무 / Key Responsibilities:** 풀스택 개발, REST API 설계, 실시간 시스템, 인증/권한(RBAC), 배포 자동화 / Full-Stack, REST API, Real-time Systems, Auth & RBAC, CI/CD

---

### ISHONCH Electronics Retails — IT 팀원 / IT Team Member

`2022.05 – 2023.11` | 1년 7개월 / 1 year 7 months

**2,000+ SKU를 관리하는 전자제품 유통 체인**을 위한 확장 가능한 제품 카탈로그·재고 관리 API를 Node.js (NestJS & Express)로 구축했습니다.
Built a scalable product catalog and inventory API on Node.js (NestJS & Express) for an electronics retail chain managing **2,000+ SKUs**.

- **[문제]** 제품 수 증가로 검색 쿼리 평균 응답 시간이 800ms까지 상승 → **[해결]** MongoDB 복합 인덱스 + Aggregation Pipeline 기반 데이터 모델 재설계 → **[성과] 쿼리 응답 시간 60% 단축 (800ms → 320ms)**
  Query response time dropped from 800ms to 320ms (**60% faster**) after redesigning MongoDB data models with compound indexes and aggregation pipelines
- **[문제]** 여러 매장 지점 간 재고 불일치로 주문 오류 빈번 → **[해결]** 자동 재고 동기화 기능 + 충돌 해결 로직 + 감사 로그(Audit Log) 구현 → **[성과] 지점 간 재고 오차 사실상 제거**
  Built automatic multi-branch inventory sync with conflict resolution and audit logging — eliminated stock discrepancies across store branches
- CRUD / 검색 / 필터링 / 벌크 처리를 포함하는 **30+ REST API 엔드포인트** 개발
  Developed 30+ REST API endpoints supporting CRUD, search, filtering, and bulk processing
- **JWT 기반 인증** + 3단계 RBAC(staff / manager / admin) 권한 시스템 구현
  Implemented JWT authentication and 3-level RBAC (staff / manager / admin)
- **AWS (EC2, S3)** 배포, 자동 백업 스크립트, 로깅, 모니터링 구성으로 고가용성 확보
  Deployed on AWS (EC2, S3) with automated backups, logging, and monitoring for high availability

**주요직무 / Key Responsibilities:** 백엔드 API 설계, 데이터베이스 최적화, 인증/권한, AWS 배포 / Backend API, DB Optimization, Auth, AWS Deployment

---

## 자격증 / Certifications

| 취득일 / Date | 자격증명 / Certification                                               | 발급기관 / Issuer |
| ------------- | ---------------------------------------------------------------------- | ----------------- |
| 2024.11       | 주니어 침투 테스터 과정 / Junior Penetration Tester Course (TryHackMe) | TryHackMe         |

---

## 어학 / Languages

| 언어 / Language    | 수준 / Proficiency                                              |
| ------------------ | --------------------------------------------------------------- |
| 한국어 / Korean    | 업무 회화 가능 (한국 4년제 대학 졸업, 4년 거주) · TOPIK 준비 중 |
| 영어 / English     | 비즈니스 회화 가능 / Business-level                             |
| 터키어 / Turkish   | 비즈니스 회화 가능 / Business-level                             |
| 우즈베크어 / Uzbek | 원어민 / Native                                                 |

---

## 포트폴리오 / Portfolio

- **GitHub:** [github.com/Ali747711](https://github.com/Ali747711)
- **Portfolio Website:** [portfolio-nabiev-na.vercel.app](https://portfolio-nabiev-na.vercel.app/)
- **포트폴리오 PDF / Portfolio PDF:** [포트폴리오.pdf](https://file2.jobkorea.co.kr/Net/Mng/UserDown/ResumeAttach?idx=13158336)
- **이력서 PDF / Resume PDF:** [이력서-ali.pdf](https://file2.jobkorea.co.kr/Net/Mng/UserDown/ResumeAttach?idx=13305170)

---

## 희망근무조건 / Desired Work Conditions

|                                     |                                                                                                               |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **고용형태 / Employment Type**      | 정규직 / Full-time                                                                                            |
| **희망근무지 / Preferred Location** | 서울전지역, 부산전지역 / All of Seoul, All of Busan                                                           |
| **희망연봉 / Desired Salary**       | 면접 후 결정 / To be determined after interview                                                               |
| **지원분야 / Target Roles**         | **풀스택개발자 (Node.js / Next.js 중심)**, 웹개발자 / Full-Stack Developer (Node.js / Next.js), Web Developer |

3개국(우즈베키스탄·러시아·터키) 컨설팅 고객 을 대상으로 클라이언트 온보딩, 문서 관리, 프로젝트 추적 기능을 갖춘 핵심 웹 플랫폼을 구축·운영했습니다.

- [문제] 고객 대시보드 초기 로딩이 3.2초로 느려 이탈률이 높았음 → [해결] Next.js SSR 전환, 이미지 Lazy Loading, Upstash Redis API 응답 캐싱 적용 → [성과] 페이지 로드 시간 40% 단축 (3.2s → 1.9s)
  Reduced initial dashboard load from 3.2s to 1.9s (40% faster) by migrating to Next.js SSR, adding image lazy loading, and caching API responses with Upstash Redis
- [문제] 컨설턴트-고객 간 이메일 기반 소통으로 평균 응답이 6시간 이상 지연 → [해결] Socket.io 기반 실시간 메시징 시스템 구축 (읽음 확인, 타이핑 인디케이터 포함) → [성과] 평균 응답 시간 10분 이하로 단축
  Built a real-time messaging system with Socket.io (read receipts, typing indicators) — reduced consultant-client response time from 6+ hours to under 10 minutes
- React / Next.js / TypeScript 기반 **15+ 페이지의 역할 기반(RBAC) 클라이언트 관리 대시보드** 설계 (고객·컨설턴트·관리자 뷰)
  Designed a 15+ page role-based client management dashboard (client / consultant / admin views) with React, Next.js, TypeScript
- NestJS + PostgreSQL 기반 40+ RESTful API 엔드포인트 구현 (문서 업로드, 진행률 추적, 결제 모듈 포함)
  Implemented 40+ RESTful API endpoints on NestJS + PostgreSQL (document upload, progress tracking, payment module)
- JWT + Refresh Token 로테이션**, 4단계 RBAC, 세션 관리 시스템 구현 및 Upstash Redis Rate Limiting**으로 API 남용 방지
  Implemented JWT + Refresh Token rotation, 4-level RBAC, and Upstash Redis rate limiting
- Docker 멀티스테이지 빌드 + Nginx 리버스 프록시 + PM2를 활용한 무중단 배포 파이프라인 구성, Cloudinary 연동
  Set up zero-downtime deployment (Docker multi-stage / Nginx / PM2) and integrated Cloudinary for document handling

주요직무 / Key Responsibilities: 풀스택 개발, REST API 설계, 실시간 시스템, 인증/권한(RBAC), 배포 자동화 / Full-Stack, REST API, Real-time Systems, Auth & RBAC, CI/CD
