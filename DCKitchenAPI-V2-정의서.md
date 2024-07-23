## Revision
|날짜|내용|작성자|
|-|-|-
|2024-07-23|- DCKitchenAPI 초안 작성<br>- 시나리오 작성|권남훈|
|2024-07-xx|- API 설계 및 작성 |   TODO   |


## API Version 
* [API Versioning 3가지 방법 - 참고 자료](https://restfulapi.net/versioning/)
* API Version은 Request Header에 다음과 같이 설정한다.

```
Accept: application/vnd.digicap.v2+json
```

## API Header
* 요청 API 중에서 Body에 json 데이터를 전달하는 경우에는 아래와 같이 Content-Type을 설정한다.
```
Content-Type: application/json; charset=utf-8
```

## API URL 구조
* Kitchen Server API URL 구조는 IP:PORT/api/Kitchen/{상세URL} 이다.
```
http://IP:PORT/api/Kitchen
```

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
***
## WSS
### STOMP
## WSS STOMP Version
* 1.2

***
## Sequence Diagram
```mermaid
sequenceDiagram
    actor Emploee as 직원
    participant Kiosk as 키오스크
    participant DCCaffeAPI as 카페API
    participant Database as 데이터베이스

    box rgb(255, 255, 234) New System
    participant AWSSQS as AWS<br/>SQS
    participant DCKitchenAPI as 주방API
    participant KitchenDisplay as 주방<br/>디스플레이
    end
    actor Barista as 바리스타
    
    Note over Emploee: TO-BE 음료 주문 시나리오
    activate AWSSQS

    activate Kiosk
    Emploee->>Kiosk: 직원 인증
    Kiosk->>+DCCaffeAPI: 영수증 번호 요청
    DCCaffeAPI->-Kiosk: 영수증 번호 응답
    Kiosk->>+DCCaffeAPI: 메뉴 목록 조회
    DCCaffeAPI->-Kiosk: 메뉴 목록 응답
    Emploee->>Kiosk: 메뉴 선택
    Emploee->>Kiosk: 구매 결정
    Kiosk->>+DCCaffeAPI: 구매 요청

    DCCaffeAPI->>+AWSSQS: 전자 영수증 발행
    AWSSQS->>-DCCaffeAPI: 발행 성공 응답
    DCCaffeAPI->>+Database: 구매 내역 저장
    Database->>-DCCaffeAPI: 저장 성공

    DCCaffeAPI->>-Kiosk: 구매 요청 응답
    Kiosk->>Emploee: 구매 완료
    deactivate Kiosk

    activate KitchenDisplay
    loop every few seconds
    activate DCKitchenAPI
    DCKitchenAPI->>+AWSSQS: 대기 영수증 조회
    AWSSQS->>-DCKitchenAPI: 대기 영수증 응답
    DCKitchenAPI->>+KitchenDisplay: 영수증(주문) 전달<br>(WSS://)
    KitchenDisplay->>-DCKitchenAPI: 수취 응답
    deactivate DCKitchenAPI
    end

    activate Barista
    Barista-->>KitchenDisplay: 영수증 확인
    deactivate KitchenDisplay

    activate Barista
    note right of Barista: 음료 제조
    Barista->>+KitchenDisplay: 완료 선택
    deactivate Barista

    KitchenDisplay->>+DCKitchenAPI: 영수증 완료 요청
    DCKitchenAPI->>+Database: 상태 업데이트
    Database->>-DCKitchenAPI: 업데이트 성공
    DCKitchenAPI->>+AWSSQS: 대기 영수증 삭제
    AWSSQS->>-DCKitchenAPI: 삭제 성공
    DCKitchenAPI->>-KitchenDisplay: 영수증 완료 요청
    KitchenDisplay->>-Barista: 영수증 사라짐

    deactivate AWSSQS

    Barista->>Emploee: 음료 전달
    deactivate Barista
```
## WSS IF 규격 정의
### Request Path
```http
GET /wss/kitchen 하위 경로
```
### STOMP
### Message 규격
```json
{

}
```

## API 목록
* Kitchen Display(주방)에서 필요한 API
  * [대기 전자 영수증 전달(WSS://)](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EB%A9%94%EB%89%B4-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C)
  * [제조 완료](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EB%A9%94%EB%89%B4-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C)

* DCCaffeAPI Server에서 필요한 기능(내용 이관 예정)
  * [전자 영수증 발행](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EB%A9%94%EB%89%B4-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C)

* 백오피스에서 필요한 Ktichen API
  * 없음.

***
### 대기 전자 영수증 전달
Kitchen Display로 대기 전자 영수증을 전달 한다.
```WSS KitchenDisplay
GET /wss/kitchen
[Headers]
Upgrade: websocket
Connection: Upgrade
...
```

#### Parameter
> 영수증 목록

**Name**  |**Type** |**Description**
----------|---------|---------------
`type`|string|**옵션**. append, all

#### Response Example
```json
{
  "receipts": [
    {
      "receipt_id": 7,
      "purchased_date": "2018-11-12T13:12:12+0900",
      "purchases": [
        {
          "category": 100,
          "code": 1,
          "price": 1000,
          "type": "ICED",
          "size": "SMALL",
          "count": 5
        },
        {
          "category": 200,
          "code": 8,
          "price": 1500,
          "type": "HOT",
          "size": "REGULAR",
          "count": 1
        }
      ]
    },
    {
      "receipt_id": 8,
      "purchased_date": "2018-11-12T13:12:12+0900",
      "purchases": [
        {
          "category": 100,
          "code": 1,
          "price": 1000,
          "type": "ICED",
          "size": "SMALL",
          "count": 5
        },
        {
          "category": 200,
          "code": 8,
          "price": 1500,
          "type": "HOT",
          "size": "REGULAR",
          "count": 1
        }
      ]
    }
  ]
}
```

***