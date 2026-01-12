## Logstash


### input > file 
- `start_partition` : 로그스태시가 새로운 파일을 인식하였을 때 파일을 어디서부터 읽을것인지에 대한 옵션
  - "beginning","end" : 파일의 처음/끝 을 설정할 수 있다. 
- `sincedb` : db 파일을 어디까지 읽었는지 기록하는 파일이다.
  - 로그스태시를 재실행했을 경우 `start_partition` 을 보고 파일을 불러오는것이 아닌, `sincedb` 파일을 읽어 기록되어있는 위치부터 파일을 읽는다.

### filter > mutate
* split
* rename : 필드 이름을 변경한다.
* replace : 해당 필드값을 특정 값으로 변경한다.
* uppercase,lowercase
* join
* gsub : 정규식이 일치하는 항목을 다른 문자열로 대체한다.
* merge : 특정 필드를 다른 필드에 포함시킨다. 
* coerce : null 필드값에 기본값을 넣어준다.
* strip: 필드값의 좌우 공백을 제거한다. 

### Logstash input/file 의 한계
* file input 은 텍스트 기반 파일만 처리한다.
  * ⭕️ .log, .txt, .csv, .json 
  * ❌ .xlsx, .xls (바이너리 포맷)
  
### xlsx -> .csv 파일 변환
  * 다른이름으로 저장, 쉼표로 구분 -> filter{csv{ 에서  `separator => ","` 설정하면 된다. -> 엑셀형식 데이터 가져올수있음

### 컬럼명
`autogenerate_column_names => true` : 컬럼명을 자동으로 붙여준다 (컬럼명1, 컬럼명2, 컬럼명3.. )
`mutate.rename ` :  정적매핑만 가능하다 (컬럼개수가 동일할때, 계산이 필요한 동적 규칙은 불가하다)
`ruby` 필터 : 컬럼 개수가 가변, 동적필드를 생성할때 사용한다.  (ruby 문법을 사용한다)
