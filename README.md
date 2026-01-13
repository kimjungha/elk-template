# Docker 기반 Elastic Stack(ELK) 구축 가이드

### 📦 포함 구성요소

공식 Elastic Docker 이미지 기반으로 구성됩니다.
- 	Elasticsearch → 검색 & 분석 엔진 
- 	Logstash → 로그 수집/가공 파이프라인
- 	Kibana → 시각화 및 관리 UI


### 🚀 빠른 시작
```bash
docker compose up setup
docker compose up
```

- .env 파일에 비밀번호 값을 넣고 `docker compose up setup` 을 넣고 실행하면 그 값이 Elasticsearch 사용자 비밀번호로 설정됩니다.
- `docker compose up setup` : 최초 1회 또는 보안 초기화용
-  `docker compose up` : 평소 ELK 켜는 명령 (설정을 변경했다면 위 명령어를 사용하여 다시 켜야합니다.)


`docker compose up`
- Elasticsearch , Logstash, Kibana 이미 설정된 상태 그대로 컨테이너를 올리는 명령어 
- 기존 볼륨 사용
- 기존 사용자/비밀번호 그대로 유지 
- 설정 파일만 읽어서 실행 

`docker compose up setup`
- setup 이라는 일회성 초기화 컨테이너 실행 (최초 실행)
- env 파일을 기준으로 elastic,kibana_system,logstash_internal 사용자 생성/초기화
- 사용자별 Role 매핑 
- 보안 초기화 (인증활성화, 내부 계정 연결 정리)


### 🔓 비밀번호 초기화 방법 
1. Elasticsearch bash 접속 : docker exec -it <elasticsearch 이름> bash
2. Kibana,Elasticsearch 원하는것들 비밀번호 초기화 가능 : `elasticsearch-reset-password -u kibana_system`
`   elasticsearch-reset-password -u elastic`
3. 다시 재실행 : `docker compose down` , `docker compose up -d`

### 📥 로그 데이터 넣기 (테스트)
`cat logfile.log | nc localhost 50000`
- Logstash 는 TCP 50000 포트를 열어두었다. 

### 🚰Logstash 설정
-	파일: logstash/config/logstash.yml
-	파이프라인: logstash/pipeline/logstash.conf
