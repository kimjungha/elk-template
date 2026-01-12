## Elasticsearch

- elasticsearch 안에서 kibana 를 연결할 수 있는 비밀번호, kibana 사용자 비밀번호 ('elastic') 모두 재정의가 가능하다 


### 처음에 docker-compose 를 했는데 인증문제를 겪는다면
* 비밀번호를 초기화하여 다시 compose up 한다! (가장 빠르다)
1. Elasticsearch bash 접속 `docker exec -it <elasticsearch 이름> bash`
2. Kibana, elasticsearch 비밀번호 초기화
`   elasticsearch-reset-password -u kibana_system`
`   elasticsearch-reset-password -u elastic`
3. 재실행
   `Docker compose down ` , `docker compose up -d` 한다 