# 👋 임준우 (Junewoo Lim)

**Backend Developer** 🌱

Java와 Spring Boot로 API와 데이터 처리 흐름을 개발합니다.<br>
DB와 외부 저장소의 정합성, AI 결과의 검증과 반영, 모니터링까지 직접 확인하는 개발자입니다.

I'm interested in ...
* 🙋 실제 사용자가 쓰는 서비스를 만들고, 인터뷰와 피드백으로 고쳐 나가는 일
* 🔗 DB와 검색 엔진·파일 저장소·AI 결과가 어긋나지 않는 데이터 흐름
* 📈 개선 전후를 숫자로 재서 확인하는 성능 개선

* * *

## 🚀 Projects

### [캐치홀 CatchHole](https://www.catchhole.com) — 웹소설 설정 관리 서비스
##### 2026.04 - ing · 팀장 / 풀스택 개발 · AI·SW마에스트로 제17기
웹소설 원고에서 인물과 세계관 설정을 자동으로 추출하고, 작가가 원문 근거를 확인하며 회차별 설정집을 관리하는 서비스입니다.

* 10월 프리뷰 공개 후 한 달 만에 **회원 약 500명**, 누적 원고 **약 1천만 자**
* 설정 추출과 기존 설정 비교·병합 판단으로 LLM 파이프라인을 나누고 관련 설정만 전달해 정답지 기준 **F1 약 67% → 약 88%**
* 인물별 비교·세계관 연결 요청을 묶고 구간별 추출을 병렬화해 **LLM 요청 수 66.7% 감소, 원고 분석 시간 30.3% 단축**
* 분석 상태 전체 복사를 확정 설정 지문과 대상별 조회로 바꿔 **분석 시작 16.2초 → 0.27초**
* Java API(인증·작업 할당·결과 검증)와 Python AI Worker(장시간 LLM 처리)를 분리하고 lease·heartbeat로 작업 처리 권한 관리
* Prometheus·Grafana·Tempo로 API 응답, 분석 대기, Worker 실행, LLM 호출 지연을 나눠 관측
* 작가 인터뷰와 서비스 내 피드백을 반영해 설정 자동 반영을 기본 흐름으로 전환

`Java 21` `Spring Boot` `Python` `OpenAI API` `PostgreSQL` `Redis` `AWS` `Docker` `GitHub Actions` `Prometheus` `Grafana`

🔗 [Backend (Java)](https://github.com/catchhole-soma/catchhole-backend-java) · [AI Worker (Python)](https://github.com/catchhole-soma/catchhole-backend-ai) · [Frontend](https://github.com/catchhole-soma/catchhole-front)

### Skill Up — IT 행사·교육 정보 플랫폼
##### 2025.09 - 2026.05 · 백엔드 개발 · 7인 팀
주니어 IT 직군을 위해 개발 행사와 기술 아티클을 모아 검색하고 추천하는 서비스입니다.

* Elasticsearch로 동의어·부분 일치 검색을 구현하고, DB의 활성 동의어를 Synonyms API로 직접 발행해 동의어 변경마다 하던 전체 재색인 제거
* Spring 트랜잭션 이벤트와 Outbox로 DB 커밋 후 검색 색인과 S3 파일 정리를 처리하고, 실패한 작업은 스케줄러로 재처리
* 최근 3개월의 조회·북마크·신청 링크 클릭에 가중치를 둔 행동 기반 행사 추천

`Java` `Spring Boot` `JPA` `MySQL` `Elasticsearch` `S3` `Nginx` `Docker`

🔗 [Repository](https://github.com/SKILLUP-BACKEND/SKILLUP)

### Running Mate — 러닝 코스·크루 플랫폼
##### 2024.09 - 2024.12 · 백엔드 개발 · 인하대학교 컴퓨터공학종합설계
* 크루 생성·검색, 가입 승인, 일정 참여와 출석, 리더 변경 API와 S3 이미지 업로드·삭제 구현
* API 명세와 Swagger로 프론트엔드와 연동하고, 리뷰를 반영해 응답 조립을 Mapper로 분리

`Java` `Spring Boot` `JPA` `PostgreSQL` `S3`

🔗 [Repository](https://github.com/FollowMe-team/RunningMate-Backend)

## 🔬 Technical Practice

| Repository | Description |
| --- | --- |
| [webtoon-release-read-spike](https://github.com/mkshie/webtoon-release-read-spike) | 웹툰 밤 업데이트 시간대의 조회 몰림을 k6로 재현하고, 개선을 하나씩 더하며 RPS·p95·DB 쿼리 수 변화를 측정하는 개인 학습 프로젝트 (진행 중) |
| [woowacourse-precourse-monitoring](https://github.com/mkshie/woowacourse-precourse-monitoring) | 오류와 지연을 주입해 메트릭 경보 → 로그 → 같은 traceId의 트레이스 → 복구 확인까지 한 흐름으로 재현한 관측 실험 <br> `Prometheus` `Grafana` `Loki` `Jaeger` `k6` |

## ✏️ Education

### [AI·SW마에스트로 제17기](https://www.swmaestro.ai/) (서울센터)
##### 2026.04 - 2026.12
* 과학기술정보통신부가 추진하는 프로젝트 중심의 SW 인재 양성 과정
* 현업 멘토 3인의 멘토링을 받으며 캐치홀 기획·개발·운영

### K-Shield Jr. 제13기
##### 2024.08 - 2024.10
* 한국인터넷진흥원(KISA) 사이버보안 실무 교육 200시간 수료, 최종인증 통과
* 종합평가 2등, 우수 사이버보안 실무 인력 인증

### [인하대학교](https://www.inha.ac.kr/) 컴퓨터공학과
##### 2019.03 - 2025.08 (졸업)
* 전공 평점 4.01 / 4.50

## 📝 Certificates & Activities

| Date | Name | Description |
| --- | --- | --- |
| 2026.12 | 정보처리기사 | 한국산업인력공단 |
| 2026.12 | SQL 개발자 (SQLD) | 한국데이터산업진흥원 |
| 2026.10 | 소프트웨어 역량 검정 (TOPCIT) | Level 4 |
| 2026.09 | TOEIC Speaking | IM3 |
| 2022.09 - 2023.08 | UMC | 대학생 IT 연합 동아리. 조 운영이 흔들릴 때 주말 스터디를 제안·운영해 학기 과제 완수 |

## 🧩 Problem Solving

<p>
  <a href="https://solved.ac/mkshie">
    <img src="https://mazassumnida.wtf/api/v2/generate_badge?handle=mkshie" alt="solved.ac 프로필">
  </a>
</p>

## 🛠 Tech Stacks

###### Languages
<p>
  <img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
</p>

###### Backend
<p>
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white">
  <img src="https://img.shields.io/badge/Spring%20Data%20JPA-59666C?style=flat-square&logo=hibernate&logoColor=white">
  <img src="https://img.shields.io/badge/OpenAI%20API-412991?style=flat-square&logo=openai&logoColor=white">
</p>

###### Data
<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white">
  <img src="https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white">
</p>

###### Infra & Monitoring
<p>
  <img src="https://img.shields.io/badge/Amazon%20EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white">
  <img src="https://img.shields.io/badge/Amazon%20RDS-527FFF?style=flat-square&logo=amazonrds&logoColor=white">
  <img src="https://img.shields.io/badge/Amazon%20S3-569A31?style=flat-square&logo=amazons3&logoColor=white">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white">
  <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white">
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white">
  <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white">
</p>

* * *
