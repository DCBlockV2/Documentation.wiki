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


## 시나리오1. 사용자 등록
**V2 변경 내역**
* 사용자 등록 시 기존 RFID 외 직원ID 추가 등록
* 향후 RFID Fadeout 가능성에 따라서 RFID 와 직원ID 동시에 사용하게 변경하고, 둘 중 하나만 있으면 등록 가능하도록 변경

```
- RFCardID와 직원ID 2개를 사용
- ID는 Decimal-String Format
- 직원ID Lenth = 5
- 서버에서는 SHA256(ID) 20byte로 사용함
- 관리자 페이지에서도 20byte 해쉬문자열 표시됨
- WebAdmin에서 등록할때도 UI에서 사용자명, 5자리 ID를 입력하고 저장될 때는 SHA256(ID)로 저장됨
- 사번 및 RFID 는 개인정보와 동일한 취급을 하며, 따로 WebAdmin UI 상 원본을 확인하는 부분은 없다.
```


![image](https://github.com/user-attachments/assets/f6069275-d22f-470b-be06-2836f5af9c74)


![image](https://github.com/user-attachments/assets/68bdfb21-5c50-4268-9c0a-5043936c2222)
