## 도입시기
Kitchen API 의 경우, 기본적인 API, Stomp 등 모두 개발은 완료한 상태로 반영한다.  
단, Kitchen API 도입 후 변경되는 로직에 대해서는 Kiosk - Caffe API 에서 분기처리 한다.  
API v1 = 기존 영수증을 출력하는 분기 (영수증이 출력되면 "주문완료" 상태로 변경됨)  
API v2 = 주방 Display 를 이용해 주문관련 작업을 수행하는 분기 (사용자의 주문시 "제조대기" 상태가 되며, 주방 Display 에서 "제조완료" 처리를 하면 해당 주문이 "주문완료" 가 된다)  

## Revision
|날짜|내용|작성자|
|-|-|-
|2024-07-23|- DCKitchenAPI 초안 작성<br>- 시나리오 작성|권남훈|
|2024-07-24|- API 설계 및 작성<br>- 웹소켓 기술 정보 작성|권남훈|
|2024-07-25|- API 설계 수정 및 보완<br>- AWS SQS 기술 정보 작성<br>- 주문 상태 관리 값 설계|권남훈|
|2024-07-26|- 시나리오와 API 설계 수정 및 보완<br>- 주문 상태 관리 미사용|권남훈|
|2024-07-29|- 시퀀스 다이어그램 축약<br>- 개발 시작을 위한 API 검수, 보완, 확정|권남훈|
|2024-08-06|- API용 WebSocket publish url 수정<br>- 주문 완료 목록 API 추가|권남훈|
|2024-08-07|- 주문 취소 요청 API 추가<br>- 구매 취소 시퀀스 다이어그램 작성<br>- 불필요한 내용 삭제|권남훈|
|2024-08-14|- WebSocket API 경로,명칭 정리<br>- 시퀀스 다이어그램 추가, 수정|권남훈|
|2024-08-19|- 최종 배포 형상과 문서 일치화<br>- 시퀀스 다이어그램 추가, 수정|권남훈|
|2024-08-21|- 일부 WS API를 REST API 지원하도록 수정<br>- 문서-개발형상 최신화|권남훈|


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
* 요청은 Publish 채널을 통해서 한다.
* 응답은 공통 Subscribe 채널을 기본으로 하며, 필요시 Publish 채널에 대응되는 Subscribe 채널을 구독 한다.
```
1. Kitchen API Server WebSocket end-point
http://IP:PORT/wss/kitchen/{Pub/Sub_URL}
  1.1. Subscribe
  http://IP:PORT/wss/kitchen/sub/{channel}
  1.2. Publish
  http://IP:PORT/wss/kitchen/pub/{channel}
// TODO: 기타 하위 경로별 용도 정의
// Ex. Notification, http://IP:PORT/wss/kitchen/noti/{user_id}/{order_id} ?
```
### Header
* Initial handshake 과정에서만 HTTP로 동작하고 커넥션이 만들어지면 text message나 binary 형식으로도 사용 된다.
```
'Content-Type': 'text/plain'
'Content-Type': 'application/json'
'Content-Type': 'application/octet-stream'
etc...
```
### Body
```json
{
  // 각 IF에 요청, 응답 정의
}
```
### Error
* [API 에러](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#api-%EC%97%90%EB%9F%AC) 규격 사용

***
## AWS SQS
  * [Amazon Simple Queue Service](https://docs.aws.amazon.com/ko_kr/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-getting-started.html)
### 사용 목적
  * 발행 되는 전자 주문(영수증)이 전달 되는 장소
  * 추후 다른 용도로 확장 가능
  * [사내 서비스에 여유로운 프리티어 한도(언제나 무료)](https://aws.amazon.com/ko/free/?all-free-tier.sort-by=item.additionalFields.SortRank&all-free-tier.sort-order=asc&awsf.Free%20Tier%20Types=tier%23always-free&awsf.Free%20Tier%20Categories=*all&all-free-tier.q=sqs&all-free-tier.q_operator=AND)
    * 모든 고객이 매달 1백만 건의 Amazon SQS 요청을 무료로 이용할 수 있습니다.
### 주요 사용 기능
  * Publisher:
    * [메시지 발행하기 (SendMessage)](https://docs.aws.amazon.com/ko_kr/AWSSimpleQueueService/latest/APIReference/API_SendMessage.html)
  * Consumer:
    * [메시지 가져오기 (ReceiveMessage)](https://docs.aws.amazon.com/ko_kr/AWSSimpleQueueService/latest/APIReference/API_ReceiveMessage.html)
    * [메시지 삭제하기 (DeleteMessage)](https://docs.aws.amazon.com/ko_kr/AWSSimpleQueueService/latest/APIReference/API_DeleteMessage.html)
    * [메시지 가져오기 취소 (ChangeMessageVisibility)](https://docs.aws.amazon.com/ko_kr/AWSSimpleQueueService/latest/APIReference/API_ChangeMessageVisibility.html)
  * [모든 기능 보기](https://docs.aws.amazon.com/ko_kr/AWSSimpleQueueService/latest/APIReference/API_Operations.html)

***
## 주문서 메시지 포멧
[DCCaffeAPI-V2-정의서#메세지-큐에-저장하는-주문-데이터-포멧](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EB%A9%94%EC%84%B8%EC%A7%80-%ED%81%90%EC%97%90-%EC%A0%80%EC%9E%A5%ED%95%98%EB%8A%94-%EC%A3%BC%EB%AC%B8-%EB%8D%B0%EC%9D%B4%ED%84%B0-%ED%8F%AC%EB%A9%A7)

***
## Sequence Diagram

### 주문과 완료
```mermaid
sequenceDiagram
    %% autonumber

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

    link DCCaffeAPI: Doc-Wiki @ https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C
    link DCKitchenAPI: Doc-Wiki @ https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C
    link Database: Doc-Wiki @ https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C
    link Database: DCDatabase @ https://github.com/DCBlockV2/DCDatabase
    
    Note over Emploee: TO-BE 주문 시나리오
    activate AWSSQS

    activate Kiosk
    Emploee->>Kiosk: 직원 인증
    Kiosk->>+DCCaffeAPI: 영수증 번호 요청
    DCCaffeAPI->>+Database: 구매를 위한 영수증 ID 발급
    note right of Database: receipt_status<br>영수증 상태를 나타냄<br>-3 : Application Default<br>-2 : ALL<br>-1 : READY<br>0 : DB Default<br>1 : 취소 승인 대기중<br>2 : 취소 승인 완료
    Database->>-DCCaffeAPI: 영수증 ID 응답
    DCCaffeAPI->-Kiosk: 영수증 번호 응답
    Kiosk->>+DCCaffeAPI: 메뉴 목록 조회
    DCCaffeAPI->-Kiosk: 메뉴 목록 응답
    Emploee->>Kiosk: 메뉴 선택
    Emploee->>Kiosk: 구매 결정

    Note over Kiosk: V2 API - 구매 주문 V2
    Kiosk->>+DCCaffeAPI: 구매 주문 요청

    DCCaffeAPI->>+AWSSQS: 전자 주문서 발행
    AWSSQS->>-DCCaffeAPI: 발행 성공 응답

    DCCaffeAPI->>-Kiosk: 구매 주문 요청 응답
    Kiosk->>Emploee: 주문 완료
    deactivate Kiosk

    rect white
        KitchenDisplay-->DCKitchenAPI: 통신간 웹소켓 기반
    end

    rect rgb(240, 255, 240)
        critical 
        activate DCKitchenAPI
        KitchenDisplay->>DCKitchenAPI: 대기 주문 구독<br>(WS/WSS)
        DCKitchenAPI->>KitchenDisplay: 구독 성공
        alt Trigger
            KitchenDisplay-)+DCKitchenAPI: 전체 대기 주문 전달 요청<br>(WS/WSS)<br>- 수동 요청<br>- WebSocket Initialize
            DCKitchenAPI-)-KitchenDisplay: 성공
        end
            loop 주문 목록 전달
                DCKitchenAPI->>+AWSSQS: 주문 대기 목록 조회
                AWSSQS->>-DCKitchenAPI: 주문 대기 목록 응답(type:append)
                DCKitchenAPI->>+KitchenDisplay: 주문 목록 전달<br>(WS/WSS)
                KitchenDisplay->>-KitchenDisplay: 주문 표시
                
            end
        deactivate DCKitchenAPI
        end
    end

    activate Barista
    Barista-->>KitchenDisplay: 주문 확인

    activate Barista
    note right of Barista: 음료 제조

    critical 최종 구매 완료
        Barista->>+KitchenDisplay: 완료 선택
        deactivate Barista

        KitchenDisplay->>+DCKitchenAPI: 주문 완료 요청<br>(WS/WSS)
        rect rgb(244, 244, 244)
            DCKitchenAPI->>+DCCaffeAPI: 구매 완료 요청
            note over DCCaffeAPI: V1 API - 구매요청
            DCCaffeAPI->>+Database: 구매 내역 저장
            Database->>-DCCaffeAPI: 저장 성공
            DCCaffeAPI->>-DCKitchenAPI: 구매 완료 응답
        end
        DCKitchenAPI->>+Database: 주문 상태 변경<br>Update order satatus(30)
        Database->>-DCKitchenAPI: 업데이트 응답
        DCKitchenAPI->>-KitchenDisplay: 개별 주문 완료 채널로 주문 완료 요청 결과 응답(Publish)
        DCKitchenAPI->>KitchenDisplay: 주문 완료 목록 전달(Publish)
        KitchenDisplay->>-Barista: 주문 사라짐
    end

    deactivate AWSSQS

    Barista->>Emploee: 음료 전달
    deactivate Barista
```

### 주문 대기/완료 목록
```mermaid
sequenceDiagram
    participant Database as dckitchen<br>데이터베이스
    box rgb(255, 255, 234) New System
        participant DCKitchenAPI as 주방API
        participant KitchenDisplay as 주방<br/>디스플레이
    end

    critical 주문 대기 목록 요청 (V2)
        note right of DCKitchenAPI: Kitchen API 구독 채널 참조
        KitchenDisplay->>+DCKitchenAPI: 대기 주문 갱신 요청(Pub)<br>(/wss/kitchen/pub/refresh/pending/orders)
        DCKitchenAPI->>+Database: Select order satatus(10)
        Database->>-DCKitchenAPI: result
        opt: 필요시 구독
            DCKitchenAPI->>KitchenDisplay: 갱신 요청 응답(Pub)<br>(/wss/kitchen/sub/refresh/pending/orders)
        end
        DCKitchenAPI->>-KitchenDisplay: 당일 전체 대기 목록 응답(Pub)<br>(/wss/kitchen/sub/pending/orders)
    option 주문 완료 목록 요청 (V2)
        note right of DCKitchenAPI: Kitchen API 구독 채널 참조
        KitchenDisplay->>+DCKitchenAPI: 완료 주문 갱신 요청(Pub)<br>(/wss/kitchen/pub/refresh/completed/orders)
        DCKitchenAPI->>+Database: Select order satatus(30)
        Database->>-DCKitchenAPI: result
        opt: 필요시 구독
            DCKitchenAPI->>KitchenDisplay: 갱신 요청 응답(Pub)<br>(/wss/kitchen/sub/refresh/pending/orders)
        end
        DCKitchenAPI->>-KitchenDisplay: 당일 전체 완료 목록 응답(Pub)<br>(/wss/kitchen/sub/completed/orders)
    end
```

### 주문/구매 취소
```mermaid
sequenceDiagram
    participant DCCaffeAPI as 카페API
    participant Database as dckitchen<br>데이터베이스
    box rgb(255, 255, 234) New System
        participant DCKitchenAPI as 주방API
        participant KitchenDisplay as 주방<br/>디스플레이
    end

    critical 주문 취소 요청 (V2)
        note left of DCKitchenAPI: 주문 상태 -> 취소
        KitchenDisplay->>+DCKitchenAPI: 주문 취소
        DCKitchenAPI->>+Database: Update order satatus(20)
        Database->>-DCKitchenAPI: 성공
        DCKitchenAPI->>-KitchenDisplay: 취소 성공
    option 구매 취소 요청 (V1)
        note left of DCKitchenAPI: 구매 상태 -> 취소
        KitchenDisplay->>+DCKitchenAPI: 구매 취소
        DCKitchenAPI->>+DCCaffeAPI: 구매 취소<br>(/purchases/purchase/receipt/{{receipt_id}}/cancel)
        DCCaffeAPI->>-DCKitchenAPI: 구매 쥐소 성공
        DCKitchenAPI->>+Database: Update order satatus(40)
        Database->>-DCKitchenAPI: 성공
        DCKitchenAPI->>-KitchenDisplay: 취소 성공
    end
```

***
## STOMP API 목록
* Req/Res(Pub/Sub) 공통 사항
  * 요청은 지정된 Publish 채널을 통해서 한다.
  * 응답은 지정된 공통 구독 채널을 기본으로 하며, 개별 응답 필요시 Publish 채널에 대응되는 Subscribe 채널을 구독 한다.

* Kitchen Display(주방)에서 필요한 API
주방 디스플레이에서 사용되는 API는 WebSocket STOMP 기반과 REST 기반 두 가지로 합니다.
  * "DCaffe API 정의서.xls"의 Kitchen API 시트 참조(ver.2024-08-20)

**[WebScoket   STOMP API]**
  | Protocol | Publish Channel | Subscribe   Channel | note
-- | -- | -- | -- | --
End-Point |   |   | /wss/kitchen |   |  
[대기 주문 구독](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C) - Subscribe | WS\|WSS | - | /wss/kitchen/sub/pending/orders |  
[완료 주문 구독](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C) - Subscribe | WS\|WSS | - | /wss/kitchen/sub/completed/orders |  
~~[대기 주문 새로 고침 요청](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C) - Publish~~ | ~~WS\|WSS~~ | ~~/wss/kitchen/pub/refresh/pending/orders~~ | ~~/wss/kitchen/sub/refresh/pending/orders~~ | ~~sub before pub~~
~~[완료 주문 새로 고침 요청](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C) - Publish~~ | ~~WS\|WSS~~ | ~~/wss/kitchen/pub/refresh/completed/orders~~ | ~~/wss/kitchen/sub/refresh/completed/orders~~ | ~~sub before pub~~
~~[주문 완료 요청](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C) - Publish~~ | ~~WS\|WSS~~ | ~~/wss/kitchen/pub/order/{receipt_id}/complete~~ | ~~/wss/kitchen/sub/order/{receipt_id}/complete~~ | ~~sub before pub~~
~~[주문 취소 요청](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C) - Publish~~ | ~~WS\|WSS~~ | ~~/wss/kitchen/pub/order/{receipt_id}/cancel~~ | ~~/wss/kitchen/sub/order/{receipt_id}/cancel~~ | ~~sub before pub~~

**[REST API]**
API 이름 | Protocol | Method | URI | 설명 | 내/외부 연결 | note 
-- | -- | -- | -- | -- | -- | --
[대기 주문 새로고침 요청](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C) | HTTP/HTTPS | GET | /api/kitchen/refresh/pending/orders |  | - | 
[완료 주문 새로고침 요청](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C) | HTTP/HTTPS | GET | /api/kitchen/refresh/completed/orders |  | - | 
[주문 완료 요청](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C) | HTTP/HTTPS | GET | /api/kitchen/order/{receipt_id}/complete |  | (내부) CAFFE API | 
[주문 취소 요청](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C) | HTTP/HTTPS | GET | /api/kitchen/order/{receipt_id}/cancel |  | (내부) CAFFE API | 
[주문 목록 요청](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C) | HTTP/HTTPS | GET | /api/kitchen/order/list/{order_status} | 상태별 목록 | - | 미개발

* 백오피스에서 필요한 Ktichen API
  * 없음(필요시 추후 고려).

***
### 대기 주문 구독 - Subscribe
구독 중인 채널로 대기 주문 전달.
```
sub /wss/kitchen/sub/pending/orders
```

#### Request Parameter
> 없음.

#### Response Parameter
> 처리 방법, 리스트

**Name**  |**Type** |**Description**
----------|---------|---------------
`type`    |string   |**필수**. put: 추가된 신규 주문 목록, refresh: 새로 고침 된 전체 주문 목록
`orders`|list     |**필수**. 대기 주문 목록

#### Response Example
```json
{
    "type": "put",
    "orders": [
        {
            // DCCaffeAPIServer 영수증 데이터 포맷과 동일
        },
        ...
    ]
}
```

***
### 완료 주문 구독 - Subscribe
구독 중인 채널로 완료 주문 전달.
```
sub /wss/kitchen/sub/completed/orders
```

#### Request Parameter
> 없음.

#### Response Parameter
> 처리 방법, 리스트

**Name**  |**Type** |**Description**
----------|---------|---------------
`type`    |string   |**필수**. put: 추가된 신규 주문 목록, refresh: 새로 고침 된 전체 주문 목록
`orders`|list     |**필수**. 완료 주문 목록

#### Response Example
```json
{
    "type": "refresh",
    "orders": [
        {
            // DCCaffeAPIServer 영수증 데이터 포맷과 동일
        },
        ...
    ]
}
```

***
### 대기 주문 새로 고침 요청 - ~Publish~ -> REST, GET
대기 주문 구독 채널을 통해 전체 대기 주문을 다시 보내도록 요청 한다.<br>
refresh 작업을 호출하며 호출 성공 시 아래와 같이 응답.<br>
전체 대기 주문 목록은 "대기 주문 구독"을 통해 응답 됨.
```
(Deprecated) pub /wss/kitchen/pub/refresh/pending/orders
(Deprecated) sub /wss/kitchen/sub/refresh/pending/orders
(Deprecated) sub /wss/kitchen/sub/pending/orders
GET /api/kitchen/refresh/pending/orders
```

#### Request Parameter
> 없음.

#### Response Example
```json
{
  "result": "processing"
}
```

***
### 완료 주문 새로 고침 요청 - ~~Publish~~ -> REST, GET
완료 주문 구독 채널을 통해 전체 완료 주문을 다시 보내도록 요청 한다.<br>
refresh 작업을 호출하며 호출 성공 시 아래와 같이 응답.<br>
완료 주문 목록은 "완료 주문 구독"을 통해 응답 됨.
```
(Deprecated) pub /wss/kitchen/pub/refresh/completed/orders
(Deprecated) sub /wss/kitchen/sub/refresh/completed/orders
(Deprecated) sub /wss/kitchen/sub/completed/orders
GET /api/kitchen/refresh/completed/orders
```

#### Request Parameter
> 없음.

#### Response Example
```json
{
  "result": "processing"
}
```

***
### 주문 완료 요청 - ~~Publish~~ -> REST, GET
**최종 구매 상태**(주문 처리 완료 상태)로 만들기 위해 사용. 즉, 주문한 음료나 음식이 처리되었음. 이후 고객에게 전달 필요.
```
(Deprecated) pub /wss/kitchen/pub/order/{receipt_id}/complete
(Deprecated) sub /wss/kitchen/sub/order/{receipt_id}/complete
(Deprecated) sub /wss/kitchen/sub/completed/orders
/api/kitchen/order/{receipt_id}/complete
```

#### Request Parameter

**Name**  |**Type** |**Description**
----------|---------|---------------
`receipt_id`|integer|**필수**. url에 설정

#### Response Example
> 주문 완료 구독 채널로 완료 주문서 데이터 전달, 기존 구매 요청 API(V1) 응답을 그대로 전달
```json
HTTP/1.1 200 OK

{
  "total_price": 25000,
  "total_dc_price": 15000,
  "purchased_date": "2018-11-12T13:12:12+0900"
}
```

***
### 주문 취소 요청 - ~~Publish~~ -> REST, GET
주문을 취소한다.
주문 취소 대상은 아래 두 가지로 분류 된다.
 * 대기 중인 주문 취소
 * 완료된 주문 취소

```
(Deprecated) pub /wss/kitchen/pub/order/{receipt_id}/cancel
(Deprecated) sub /wss/kitchen/sub/order/{receipt_id}/cancel
/api/kitchen/order/{receipt_id}/cancel
```

#### Request Parameter
**Name**  |**Type** |**Description**
----------|---------|---------------
`receipt_id`|integer|**필수**. url에 설정

#### Response Example
> 구매 취소 요청 API(V1) 응답을 그대로 전달, 주문 취소의 경우도 동일하게 응답
```json
HTTP/1.1 200 OK

{
  "receipt_id": 13,
  "purchased_date": "2018-11-12T13:12:12+0900",
  "purchase_cancels": [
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
```

***
### 주문 목록 요청 - REST, GET
요청한 상태 별 당일의 주문 목록을 응답 한다.
[대기, 완료, 취소]의 상태를 가진다.
```
GET /api/kitchen/order/list/{order_status}
```

#### Request Parameter
**Name**  |**Type** |**Description**
----------|---------|---------------
`order_status`|integer|**필수**. url에 설정, [pending, complete, cancel]

#### Response Example
> 구독과 동일한 형식으로 응답
```json
{
    "type": "refresh",
    "orders": [
        {
            // DCCaffeAPIServer 영수증 데이터 포맷과 동일
        },
        ...
    ]
}
```