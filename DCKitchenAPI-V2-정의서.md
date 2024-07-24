## Revision
|날짜|내용|작성자|
|-|-|-
|2024-07-23|- DCKitchenAPI 초안 작성<br>- 시나리오 작성|권남훈|
|2024-07-24|- API 설계 및 작성<br>- 웹소켓 기술 정보 작성|권남훈|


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
## WS, WSS
* WebSocket, WebSocket Secure
* [MDN WEB DOCS(브라우저호환성)](https://developer.mozilla.org/ko/docs/Web/API/WebSockets_API), [RFC 6455 - 웹 소켓 프로토콜](https://datatracker.ietf.org/doc/html/rfc6455), [웹 소켓 API 규격](https://websockets.spec.whatwg.org)
### STOMP Version
* The Simple Text Oriented Messaging Protocol([STOMP 1.2](https://stomp.github.io/))
* [스프링 프레임워크 브로커 구현](https://docs.spring.io/spring-framework/reference/web/websocket/stomp.html)
### URL 구조
* Kitchen Server API URL 구조는 IP:PORT/wss/Kitchen/{상세URL} 이다.
```
1. Base
http://IP:PORT/wss
2. 주방(kitchen)
http://IP:PORT/wss/kitchen

// TODO: 3. 기타 하위 경로별 용도 정의
```
### Header
* Initial handshake 과정에서만 HTTP로 동작하고 커넥션이 만들어지면 text message나 binary 형식으로도 사용 된다.
```
'Content-Type': 'text/plain'
'Content-Type': 'application/json'
'Content-Type': 'application/json; charset=utf-8'
'Content-Type': 'application/octet-stream'
etc...
```
### Body
```json
{
  // 각 IF의 DTO 정의
}
```
### Error
* [API 에러](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C) 규격 사용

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

## API 목록
* Kitchen Display(주방)에서 필요한 API
  * [대기 전자 영수증 전달(WSS://)](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C)
  * [제조 완료](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EB%A9%94%EB%89%B4-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C)

* DCCaffeAPI Server에서 필요한 기능(내용 이관 예정)
  * [구매요청 내부 로직 변경(영수증 프린트 -> 전자 영수증 발행)](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EA%B5%AC%EB%A7%A4-%EC%9A%94%EC%B2%AD)

* 백오피스에서 필요한 Ktichen API
  * 없음(SQS monitoring or management 기능 필요시 추후 고려).

***
### 대기 전자 영수증 전달
Kitchen Display로 대기 전자 영수증을 전달 한다.
```http
/wss/kitchen/receipts
```

#### Parameter
> 영수증 목록

**Name**  |**Type** |**Description**
----------|---------|---------------
`type`    |string   |**필수**. append:추가 영수증(기본값), all:전체 목록
`receipts`|list     |**필수**. 구매 내역이 포함된 영수증 목록

#### Response Example
```json
{
  "type": "append",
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
### 완료 요청
전달 받은 영수증의 완료 요청을 한다.
```http
WSS /wss/kitchen/receipt/{receipt_id}/complete
```

#### Parameter
> 

**Name**  |**Type** |**Description**
----------|---------|---------------
`receipt_id`|integer|**옵션**. append, all

#### Response Example
```json
{
  "completed_date": "2024-07-24T13:13:13+0900",
  "purchase_complete": [
    {
      "category": 100,
      "code": 1,
      "price": 1000,
      "type": "HOT",
      "size": "REGULAR",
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
```

***