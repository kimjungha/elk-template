## 개선 작업

### 1. 디스크 용량 90% 넘으면 데이터 미적재

GET `http://localhost:9200/_cat/allocation?v` 
- Elasticsearch 디스크 용량을 확인할 수있다 (disk.used, disk.avail, disk.total .. )
- 90% 넘게 찬다면 자체적으로 데이터를 적재하지 않는다. 
- 개선 : 오래된 데이터는 삭제하여 저장공간을 확보한다. 

### 2. 로그 구조 개선

- 필요한 정보만 로그에 저장되도록 구조를 개선한다 
- 개선 : 동일한 값, 식별해도 의미 없는 값은 필드에서 제외한다. 

### 3. 메타 데이터 제거 

-  Filebeat, Logstash 과정을 거치면서 각자 메타 데이터들을 포함하여 Elasticsearch 에 같이 저장되고 있었다. 
- Filebeat : `host, agent, ecs,log, input`
- Logstash: `event, @version, tags`
- 위 값들은 우리가 로그를 분석하고 집계하기에 의미없는 데이터들이다.
- 개선 : `Logstash.conf `에서 해당 메타데이터 필드를 제거하여 용량을 줄인다.

### 4. 원본 데이터 중복 저장 

- Filebeat 는 message 라는 Key 에 라인단위로 데이터를 읽어서 value 에 넣는다. 
- Logstash 에서 message 의 value 를 json 으로 변환한다. 
- 즉 message, json 으로 변환한 message => 원본 데이터가 중복되어 저장되고 있는다.
- 개선 : `Logstash.conf ` 에서 json 변환 성공한 케이스는 원본 message 를 삭제하여 중복저장을 방지한다. 


### 5. 민감정보 제거
- 기존에 민감정보는 마스킹하였는데, 추가 보안적으로 삭제하도록 한다. 
- 개선 : `Logstash.conf ` 에서 민감정보필드를 remove_field 에 추가하도록 한다. 

### 6. Index Template 적용

- Index Template 가 미적용되어있다면, Elasticsearch 에서 Dynamic Mapping 을 진행하게 된다. 
- Elasticsearch 입장에서는 필드에 대한 정보가 없기에 포괄적으로 타입을 매핑하게 된다. (Ex: 이것도 필요하겠지? 이것도 필요할거야 모두적용!) 
-  기존의 String 타입의 필드들이 text, keyword 멀티필드 타입을 갖고 있다.
- 멀티필드 타입을 갖게 된다면, 한 필드에 대해 2가지씩 인덱싱이 진행되었다는점이다. 각 필드마다 2가지 인덱스가 있는 점이니 용량이 클 수밖에 없었던 구조이다. 
- 개선 : 인덱싱이 필요한 필드와 필요없는 필드(저장만 하면 되는 필드)를 구분하여 Index Template 를 생성하여 적용한다. 
- Request Body/Response Body  는  `“enabled” : false` 를 적용하여 값만 저장하고 내부의 값을 전혀 파싱하지 않도록 한다 

### 7. API 식별 기준 개선 

- API 엔드포인트에 리소스를 명확하게 하기 위해 리소스파라미터를 사용하는 경우가 있다. => 리소스 파라미터가 달라질때마다 url 이 다르게 집계된다.
- 같은 controller method 를 통하는거이기에 동일하게 집계를 하고 싶다. 
- 개선 : `Ingest Pipeline` 를 통해 ElasticSearch 를 저장하기전에 선제적으로 처리한다. 
- (`Ingest Pipeline` 은 가볍고 빠르며 URL 정규화하기에 최적화되어있다.)
