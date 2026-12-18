# 최해인 (Haein Choe)

병목을 실험으로 찾고 수치로 검증하는 백엔드 개발자입니다.
Java와 Spring으로 서비스를 만들고, AWS 인프라와 배포를 Terraform과 GitHub Actions로 직접 다룹니다.

- 이력서·포트폴리오: https://resume.haeinchoe.dev
- 기술 블로그: https://haeinchoe.dev

## 프로젝트

### GuardBench · 2026.08 – 2026.09 · 5인 팀 팀장
AI 애플리케이션이 바뀌어도 기대한 동작이 유지되는지 검증하는 회귀 테스트 플랫폼
- AI 호출을 하나씩 기다리던 Worker에 동시 처리를 넣고 실험으로 값을 정해, 78건 실행 시간을 239초에서 42.5초로 단축
- 완료 처리를 진행도 갱신과 마지막 1건 판정으로 바꿔, 491건 실행의 완료 대기를 124.5초에서 0.07초로 단축
- 저장소: [guardbench-backend](https://github.com/haeinChoe/guardbench-backend) · [guardbench-iac](https://github.com/haeinChoe/guardbench-iac)

### 42.195KM · 2025.04 – 2025.05, 개선 2026.12 · 5인 팀 테크리더
러닝 기록·크루·대회 신청·AI 챗봇을 제공하는 MSA 기반 러닝 플랫폼
- 월간 리포트 배치의 오프셋 조회를 커서로 바꿔, 30만 건 읽기를 54초에서 6초로 줄이고 누락을 0건으로 만듦
- 파일 작업의 병렬 수를 처리량 실험으로 정해, AWS에서 5만 명의 파일을 4분 25초에 업로드
- 저장소: [42-195KM-backend](https://github.com/haeinChoe/42-195KM-backend)

## 기술
Java · Spring Boot · Spring Batch · JPA · PostgreSQL · AWS (ECS, SQS, Step Functions, S3, RDS) · Terraform · GitHub Actions · Docker

## 자격증
- AWS Certified Developer – Associate
- AWS Certified Solutions Architect – Associate
- SQLD
- 정보처리기사
