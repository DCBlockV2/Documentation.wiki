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
* WSS URL 구조는 http://IP:PORT/wss/{system} 이다.
```
1. 주방
http://IP:PORT/wss/kitchen/{Publish/Subscribe URL}
  1.1. 주문
  http://IP:PORT/wss/kitchen/orders
// TODO: 기타 하위 경로별 용도 정의
// Ex. Notification, http://IP:PORT/wss/kitchen/noti/{user_id}/{order_id} ?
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
* [API 에러](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#api-%EC%97%90%EB%9F%AC) 규격 사용

***
## 주문 상태 정의
### Pending Order
"인증->메뉴 선택->주문 완료" 까지 처리 상태
### Processing Order
주방까지 주문이 들어간 상태(Kitchen Display에 표시)
### Complete Order
주방에서 주문 처리를 완료를 한 상태(Kitchen Display에서 완료 처리 -> Kitchen Display에서 삭제)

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
    
    Note over Emploee: TO-BE 주문 시나리오
    activate AWSSQS

    activate Kiosk
    Emploee->>Kiosk: 직원 인증
    Kiosk->>+DCCaffeAPI: 영수증 번호 요청
    note right of Database: receipt_status<br>영수증 상태를 나타냄<br>-3 : Application Default<br>-2 : ALL<br>-1 : READY<br>0 : DB Default<br>1 : 취소 승인 대기중<br>2 : 취소 승인 완료
    DCCaffeAPI->-Kiosk: 영수증 번호 응답
    Kiosk->>+DCCaffeAPI: 메뉴 목록 조회
    DCCaffeAPI->-Kiosk: 메뉴 목록 응답
    Emploee->>Kiosk: 메뉴 선택
    Emploee->>Kiosk: 구매 결정

    Note over Kiosk: V2 API
    Kiosk->>+DCCaffeAPI: 주문 요청

    DCCaffeAPI->>+AWSSQS: 전자 주문서 발행
    AWSSQS->>-DCCaffeAPI: 발행 성공 응답
    DCCaffeAPI->>+Database: 주문 내역 저장(구매 상태X)
    note right of Database: purchase_type<br>-2 : Application, PURCHASE_TYPE_DEFAULT<br>-1 : PURCHASE_TYPE_ALL<br>0 : 급여공제, PURCHASE_TYPE_MONTH<br>1 : 손님구매, PURCHASE_TYPE_GUEST<br>2 : -
    Database->>-DCCaffeAPI: 저장 성공

    DCCaffeAPI->>-Kiosk: 주문 요청 응답
    Kiosk->>Emploee: 주문 완료
    deactivate Kiosk

    critical 웹소켓 최초 연결
        activate DCKitchenAPI
        KitchenDisplay->>+DCKitchenAPI: WSS 연결 요청
        DCKitchenAPI->>-KitchenDisplay: WSS 연결 성공
        DCKitchenAPI->>+AWSSQS: 전체 대기 주문 조회
        AWSSQS->>-DCKitchenAPI: 전체 대기 주문 응답(type:all)
        DCKitchenAPI->>+KitchenDisplay: 주문 전달<br>(WSS://)
        KitchenDisplay->>-KitchenDisplay: 주문 표시
        deactivate DCKitchenAPI
    option 운영중
        loop 새 주문 추가
            activate DCKitchenAPI
            DCKitchenAPI->>+AWSSQS: 대기 주문 조회
            AWSSQS->>-DCKitchenAPI: 대기 주문 응답(type:append)
            DCKitchenAPI->>+KitchenDisplay: 주문 전달<br>(WSS://)
            KitchenDisplay->>-KitchenDisplay: 주문 표시
            deactivate DCKitchenAPI
        end
    option 전체 주문 리로드
        activate DCKitchenAPI
        KitchenDisplay->>DCKitchenAPI: 전체 리로드 트리거 요청
        DCKitchenAPI->>KitchenDisplay: 성공
        DCKitchenAPI->>+AWSSQS: 전체 대기 주문 조회
        AWSSQS->>-DCKitchenAPI: 전체 대기 주문 응답(type:all)
        DCKitchenAPI->>+KitchenDisplay: 주문 전달<br>(WSS://)
        KitchenDisplay->>-KitchenDisplay: 주문 표시
        deactivate DCKitchenAPI
    end

    activate Barista
    Barista-->>KitchenDisplay: 주문 확인

    activate Barista
    note right of Barista: 음료 제조

    critical 최종 구매 상태
        Barista->>+KitchenDisplay: 완료 선택
        deactivate Barista

        KitchenDisplay->>+DCKitchenAPI: 주문 완료 요청
        alt 직접 상태 변경
            DCKitchenAPI->>+Database: 상태 업데이트
            Database->>-DCKitchenAPI: 업데이트 성공
        else DCCaffeAPI 호출
            DCKitchenAPI->>+DCCaffeAPI: 상태 변경 요청
            DCCaffeAPI->>-DCKitchenAPI: 상태 변경 응답
        end
        DCKitchenAPI->>+AWSSQS: 대기 주문 삭제
        AWSSQS->>-DCKitchenAPI: 삭제 성공
        DCKitchenAPI->>-KitchenDisplay: 주문 완료 응답
        KitchenDisplay->>-Barista: 주문 사라짐
    end

    deactivate AWSSQS

    Barista->>Emploee: 음료 전달
    deactivate Barista
```

## API 목록
* Kitchen Display(주방)에서 필요한 API
  * [대기 주문 구독](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#대기-전자-영수증-전달)
  * [전체 대기 주문 요청](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#전체 대기 주문 요청)
  * [주문 처리 완료](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#주문 처리 완료)

* DCCaffeAPI Server에서 필요한 기능(내용 이관 예정)
  * [구매요청 내부 로직 변경(영수증 프린트 -> 전자 영수증 발행)](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EA%B5%AC%EB%A7%A4-%EC%9A%94%EC%B2%AD)

* 백오피스에서 필요한 Ktichen API
  * 없음(SQS monitoring or management 기능 필요시 추후 고려).

***
### 대기 주문 구독
Kitchen Display로 대기 주문을 전달 받기 위한 구독
```http
GET /orders/pending
```

#### Parameter
> 영수증 목록

**Name**  |**Type** |**Description**
----------|---------|---------------
`type`    |string   |**필수**. append:추가된 주문 정보(기본값), all:전체 주문 정보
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
### 전체 대기 주문 요청
대기 주문 구독을 통해 정합 된 전체 대기 주문을 보내도록 트리거링 한다.
```http
GET /orders/pending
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
### 주문 처리 완료
전달 받은 주문 처리 완료 처리를 한다.
```http
/orders/complete/{receipt_id}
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