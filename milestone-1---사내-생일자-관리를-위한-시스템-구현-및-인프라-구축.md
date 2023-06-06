## goal

- 사내 생일자 관리를 위한 시스템 구현
- 인프라 구축

## details

- [x] 생일자 관리 api 구현
    - [x] 생일자 입력 api - csv 형태
    - [x] 생일자 조회 api - json & csv 형태
- [x] 생일자 slack 알림 스케줄러 구현
    - [x] 매월 1일 9시에 해당 월 생일자 알림
    - [x] 매일 9시에 해당 일 생일자 알림
- [x] 인프라 구축
    - [x] aws lightsail
    - [x] docker 세팅

## review

- 비개발자도 excel export 등으로 관리할 수 있도록 csv 를 고려 하였습니다.
- aws lambda 를 활용할 수도 있지만, 개발 & 관리 편의를 위해 aws lightsail 를 활용합니다.