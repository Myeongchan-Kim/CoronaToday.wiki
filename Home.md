# Backend-API
기본적으로 맨 위의 지도의 확진자 화면은 프론트에서 직접 그림. 그 아래 컨텐츠 불러오는 부분을 백엔드에서 맡아주면 될 것 같습니다. 
## Get a new article
  - 호출하는 ID의 article하나를 반환
  - URL: TBD    
  - Method: GET
  - URL Params
    - Required: artice_id=[integer]
  - Data Params
  - Success Response:
    - Code: 200
    Content: { id : 12 }
  - Error Response:
    - Code: 401 UNAUTHORIZED
    Content: { error : "Log in" }
    - Code: ??? ?????????????
    Content: { error : "wrong article number" }
  - Sample Call:
```
미정
```
## Post a new article
  - article 하나를 등록함. article은 최대 그림1 + text1 만 가능.

## Delete an article
  - 기존의 article을 삭제

## Add thumb-up
  - 추천 +1

## Add thumb-down
  - 꺼져라 +1
