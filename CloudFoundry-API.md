CloudFoundry 의 API 호출 방법
1. API 호출
* 일반적으로 cf login 이후에 cf cli를 통해 api 호출한다 
* cf login /v2/command 형식

* org 출력 

 `# cf curl /v2/organizations`
	
* org 별 메모리 사용

 `# cf curl /v2/organizations | jq -r '.resources[].metadata.url' | xargs -I %s cf curl %s/memory_usage`
	
 `# cf curl /v2/organizations | jq -r '.resources[].metadata.url' | xargs -I %s cf curl %s/memory_usage | jq -s 'reduce .[].memory_usage_in_mb as $item (0; . + $item)'`

여기서 
* jq 
 * Json 형식의 data를 slice/filter/map/transform등 data를 handling하는  command 라인이다
   리눅스의 sed, awk, grep과 비슷한 기능이라고 생각하면 이해가 쉽다
 * 설치(ubuntu 기준)
  `# apt-get install jq`
