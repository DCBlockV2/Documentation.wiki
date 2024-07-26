## Revision
|날자|내용|작성자|
|-|-|-
|2024-07-26|- WebAdmin Page 시나리오 별 시퀀스 다이어그램 생성<br>- 영수증 번호 요청 V2 API<br>- 다이어그램 추가|명성|



## API 에러
* 제공하는 모든 API의 HTTP Status 200이면 성공이다. 
* API의 Response Http Status가 200이면 각각의 API에서 정의된 응답이 json 형태로 전달된다.
* Http Status 200을 제외한 3xx, 4xx, 5xx 에러는 아래와 같이 전달된다.

Name  |type  |Description
------|------|-----------
code  |int   |Reservd. 확장이 필요하면 사용, 현재는 HTTP STATUS가 전달 
reason|string|에러 이유

```json
{
    "code": 500,
    "reason": "unknown exception"
}
```


## 시나리오1. 음료 주문
**V2 변경 내역**
* 얼굴 인증 추가로 인한 변경되는 API 없음.

```
- RFCardID와 직원ID는 Decimal-String Format 이다.
- 직원ID 길이는 5 이다.
- 서버로 전달될 때는 SHA256(ID)로 올리기 때문에 20byte로 동일하고, 관리자 페이지에서도 20byte 해쉬문자열로 보이게 된다.
- 직원 번호를 Admin에서 등록할때도 UI에서 사용자명, 5자리 ID를 입력하고 저장될 때는 SHA256(ID)로 저장되어야 한다.
```
