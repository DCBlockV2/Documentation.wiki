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
1. Kitchen API Server WebSocket end-point
http://IP:PORT/wss/kitchen/{Pub/Sub_URL}
  1.1. 주문 확인(Subscribe)
  http://IP:PORT/wss/kitchen/order/{channel}
  1.2. 주문 요청(Publish)
  http://IP:PORT/wss/kitchen/api/{request}/**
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
([모든 기능 보기](https://docs.aws.amazon.com/ko_kr/AWSSimpleQueueService/latest/APIReference/API_Operations.html))

### 주문서 메시지 포멧
[DCCaffeAPI-V2-정의서#메세지-큐에-저장하는-주문-데이터-포멧](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EB%A9%94%EC%84%B8%EC%A7%80-%ED%81%90%EC%97%90-%EC%A0%80%EC%9E%A5%ED%95%98%EB%8A%94-%EC%A3%BC%EB%AC%B8-%EB%8D%B0%EC%9D%B4%ED%84%B0-%ED%8F%AC%EB%A9%A7)

***
## 주문 상태 정의
기존 구매 후 영수증 상태(receipt_status)는 구매/취소 승인 대기중/취소 승인 완료 주문 상태이다.

~주문 대기 상태 등록&주문 완료 처리(AWS SQS)와 관리 위해서는 주문 상태 세분화가 필요하다고 판단 된다.~

  * 변경 설계 포인트 : 키오스크 구매 -> (V2 API)주문 대기열에 등록, DB 로직 X -> 주방 전달, 완료 처리 -> 주문 대기열 삭제 -> (V1 API)구매 완료,DB 로직 O

[V1 데이터베이스 정의](https://github.com/DCBlock/Documentation/wiki/%EB%8D%B0%EC%9D%B4%ED%83%80%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EC%A0%95%EC%9D%98#purchases-table)

  * 영수증 상태 (receipt_status)
    * -1(초깃값) / 0(구매) / 1(구매취소대기) / 2(취소완료)
  * Code Table

Value  |Type  |Description
------|------|-----------
-3|integer|Application Default
-2|integer|ALL
-1|integer|READY
0|integer|DB Default
1|integer|취소 승인 대기중
2|integer|취소 승인 완료

  * 구매 타입 (purchase_type)
    * 0(월말결재) / 1(손님결재) / 2(이월)
  * Code Table

Value  |Type  |Description
------|------|-----------
-2|integer|Application, PURCHASE_TYPE_DEFAULT
-1|integer|PURCHASE_TYPE_ALL
0|integer|급여공제, PURCHASE_TYPE_MONTH
1|integer|손님구매, PURCHASE_TYPE_GUEST
2|integer|-

~### Pending (Pending Order or Ordered)~
~"인증->메뉴 선택->주문 완료" 까지 처리 상태(대기열에 로드 되지 않음)~
~### Processing (Processing Order)~
~주문 대기열에 로드된 상태(자동프로세스:대기열->DCKitchenAPI->Kitchen Display에 표시)~
~### Complete (Complete Order)~
~주방에서 주문 처리(제조)를 완료를 한 상태(Kitchen Display에서 완료 처리 -> Kitchen Display에서 삭제 -> ...)~
~### 신규 필드~
~pending->processing->complete~
~Value  |Type  |Description~
~------|------|-----------~
~0|integer|pending~
~1|integer|processing~
~2|integer|complete~

~> 또는 receipt_status 값 확장 : 3, 4, 5~

***
## Sequence Diagram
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

    Note over Kiosk: V2 API - 구매 등록
    Kiosk->>+DCCaffeAPI: 주문 요청

    DCCaffeAPI->>+AWSSQS: 전자 주문서 발행
    AWSSQS->>-DCCaffeAPI: 발행 성공 응답
    %% DCCaffeAPI->>+Database: 주문 내역 저장(구매 상태X)
    %% note right of Database: purchase_type<br>-2 : Application, PURCHASE_TYPE_DEFAULT<br>-1 : PURCHASE_TYPE_ALL<br>0 : 급여공제, PURCHASE_TYPE_MONTH<br>1 : 손님구매, PURCHASE_TYPE_GUEST<br>2 : -
    %% Database->>-DCCaffeAPI: 저장 성공

    DCCaffeAPI->>-Kiosk: 주문 요청 응답
    Kiosk->>Emploee: 주문 완료
    deactivate Kiosk

    rect white
        KitchenDisplay-->DCKitchenAPI: 통신간 웹소켓 기반
    end

    rect rgb(240, 255, 240)
        critical 
        activate DCKitchenAPI
        KitchenDisplay->>DCKitchenAPI: 대기 주문 구독<br>(WSS://)
        DCKitchenAPI->>KitchenDisplay: 구독 성공
        alt Trigger
            KitchenDisplay-)+DCKitchenAPI: 전체 대기 주문 전달 요청<br>(WSS://)<br>- 수동 요청<br>- WebSocket Initialize
            DCKitchenAPI-)-KitchenDisplay: 성공
        end
            loop 주문 목록 전달
                DCKitchenAPI->>+AWSSQS: 주문 대기 목록 조회
                AWSSQS->>-DCKitchenAPI: 주문 대기 목록 응답(type:append)
                DCKitchenAPI->>+KitchenDisplay: 주문 목록 전달<br>(WSS://)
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

        KitchenDisplay->>+DCKitchenAPI: 주문 완료 요청<br>(WSS://)
        %% alt 직접 상태 변경
        %%     DCKitchenAPI->>+Database: 상태 업데이트
        %%     Database->>-DCKitchenAPI: 업데이트 성공
        %% else DCCaffeAPI 호출
        %%     DCKitchenAPI->>+DCCaffeAPI: 구매 완료 요청
        %%     DCCaffeAPI->>-DCKitchenAPI: 구매 완료 응답
        %% end
        rect rgb(244, 244, 244)
            DCKitchenAPI->>+DCCaffeAPI: 구매 완료 요청
            note over DCCaffeAPI: V1 API - 구매요청
            DCCaffeAPI->>+Database: 구매 내역 저장
            Database->>-DCCaffeAPI: 저장 성공
            DCCaffeAPI->>-DCKitchenAPI: 구매 완료 응답
        end
        DCKitchenAPI->>+AWSSQS: 대기 주문 삭제
        AWSSQS->>-DCKitchenAPI: 삭제 성공
        alt (옵션)<br>별도의 완료 대기열 관리
            DCKitchenAPI->>+AWSSQS: 완료 대기열에 저장
            note left of AWSSQS: 일정 시간 저장,<br>취소or완료 모니터링
            AWSSQS->>-DCKitchenAPI: 완료 대기열에 저장
        end
        DCKitchenAPI->>-KitchenDisplay: 주문 완료 응답
        KitchenDisplay->>-Barista: 주문 사라짐
    end

    deactivate AWSSQS

    Barista->>Emploee: 음료 전달
    deactivate Barista
```

## STOMP API 목록
* Kitchen Display(주방)에서 필요한 API
주방 디스플레이에서 사용되는 API는 WebSocket STOMP를 기반으로 합니다.
  * [주문 대기 목록(Server->Display)](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%A3%BC%EB%AC%B8-%EB%8C%80%EA%B8%B0-%EB%AA%A9%EB%A1%9Dserver-client)
  * [대기 주문 리로드 요청(Display->Server)](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EB%8C%80%EA%B8%B0-%EC%A3%BC%EB%AC%B8-%EB%A6%AC%EB%A1%9C%EB%93%9C-%EC%9A%94%EC%B2%ADclient-server)
  * [주문 준비 완료(Display->Server)](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%A3%BC%EB%AC%B8-%EC%A4%80%EB%B9%84-%EC%99%84%EB%A3%8Cclient-server)
  * [주문 완료 목록(Server->Display)](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%A3%BC%EB%AC%B8-%EC%99%84%EB%A3%8C-%EB%AA%A9%EB%A1%9Dserver-client)
  * [주문 취소 요청(Display->Server))](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%A3%BC%EB%AC%B8-%EC%99%84%EB%A3%8C-%EB%AA%A9%EB%A1%9Dserver-client)

* 백오피스에서 필요한 Ktichen API
  * 없음(SQS monitoring or management 기능 필요시 추후 고려).

***
### 주문 대기 목록(Server->Client)
구독 중인 채널로 대기 주문 전달.
```http
ws /order/pending
```

#### Response Parameter
> 처리 방법, 리스트

**Name**  |**Type** |**Description**
----------|---------|---------------
`type`    |string   |**필수**. append:추가된 신규 주문 목록(기본값), reload:전체 주문 목록
`orders`|list     |**필수**. 대기 주문 목록

#### Response Example
```json
{
    "type": "append",
    "orders": [
        {
            //---v1 영수증 번호 요청 응답 정보와 동일--------
            "receipt_id": 7,
            "name": "홍길동",
            "company": "digicap",
            "date": "2024-07-29T14:30:20+0900",
            //---v1 구매 요청 응답 정보와 동일 --------------
            "purchases_type": 0,
            "purchases": [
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
        },
        {
            //---v1 영수증 번호 요청 응답 정보와 동일--------
            "receipt_id": 8,
            "name": "임꺽정",
            "company": "digicap",
            "date": "2024-07-29T15:30:20+0900",
            //---v1 구매 요청 응답 정보와 동일 --------------
            "purchases_type": 0,
            "purchases": [
                {
                    "category": 100,
                    "code": 1,
                    "price": 1000,
                    "type": "HOT",
                    "size": "REGULAR",
                    "count": 1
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
    ]
}
```

***
### 대기 주문 리로드 요청(Client->Server)
대기 주문 구독을 통해 전체 대기 주문을 다시 보내도록 트리거링 한다.<br>
비동기로 reload 작업을 호출하며 호출 성공 시 아래와 같이 응답.<br>
완료 결과는 "주문 대기 목록"을 통해 응답 됨.
```http
ws /api/reload/orders
```

#### Response Example
```json
{
  "result": "processing"
}
```

***
### 주문 준비 완료(Client->Server)
**최종 구매 상태**(주문 처리 완료 상태)로 만들기 위해 사용. 즉, 주문한 음료나 음식이 처리되었음. 이후 고객에게 전달 필요.
```http
ws /api/complete/order/{receipt_id}
```

#### Request Parameter
> 

**Name**  |**Type** |**Description**
----------|---------|---------------
`receipt_id`|integer|**필수**. url에 설정
`(Body)`|[pending_order](https://github.com/DCBlockV2/Documentation/wiki/DCKitchenAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#response-example)|**필수**. 이전에 전달 받은 완료를 하려는 주문 내용을 그대로 전달

#### Response Example
> 완료 결과 전달, 기존 구매 요청 API(V1) 응답을 그대로 전달
```json
HTTP/1.1 200 OK

{
  "total_price": 25000,
  "total_dc_price": 15000,
  "purchased_date": "2018-11-12T13:12:12+0900"
}
```

***
### 주문 완료 목록(Server->Client)
구독 중인 채널로 완료 주문 전달.
```http
ws /completed/orders
```

#### Response Parameter
> 처리 방법, 리스트

**Name**  |**Type** |**Description**
----------|---------|---------------
`type`    |string   |**필수**. reload:전체 주문 목록(기본값)
`orders`|list     |**필수**. 완료 주문 목록

#### Response Example
```json
{
    "type": "reload",
    "orders": [
        {
            //---v2 영수증 처리 핸들, 만료 정책 시간 내 유효--------
            "receipt_handle": "AQEB2TwRWKPgYPK9klDBYSmwXtguPacGOnLRHpDiZCJSuWnXJoCZfBX5LnIca9JlD6MNNp80XAP6T4k5sF+5ldb2NGyeF+ZZoR+PgdG2VchkJHDskDRSPAhU6est3ngCERi96HPbOKGpo4i4elIOR3dUhaUiJf+QlUfKevV2RscldtkTg2qb0pSDCaFxV7lpWGMvv9ooQrYkkWWs7vPFIrzazpOFHKzWWCmunD99KPEKRme+ew2D/ipp9JM703Jy9VbnQ2s8jSICyXIF23fHEJp+Y2K7cSO3AELL4x6519xkgdiySiG0S/0cnuQ0Pjbo7Qb+",
            //---v1 영수증 번호 요청 응답 정보와 동일--------
            "receipt_id": 7,
            "name": "홍길동",
            "company": "digicap",
            "date": "2024-07-29T14:30:20+0900",
            //---v1 구매 요청 응답 정보와 동일 --------------
            "purchases_type": 0,
            "purchases": [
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
        },
        {
            //---v2 영수증 처리 핸들, 만료 정책 시간 내 유효--------
            "receipt_handle": "AQEBQsmlJzK08yy+0X/Vz/pkqgL2ADq+utRdEym8+GNHA9cQwobx4DZi4PyoT+BdqQARf3ut8DXTS9+zU/rGcGSPwSrsHBdKFn/KjKxYUy+AJ3nO3HlVA+RKYG12AJWIlpIlS8OgPN3DJc2Ra/SRt7VRMPUjmSfgUTLwJmBZ5UBXge8qY60/Dt7rqO86UfSIMfL0tpBH+aGLUea3ZEKcDei+/H3Pl5NpYe0Ysxaq8yyyZm4g5PGt5OLVLwcsY/+XsQJqL/wGAMY8932X/xgQ6xCrHvmXAE19nJKCwEbl8/0jwOM=",
            //---v1 영수증 번호 요청 응답 정보와 동일--------
            "receipt_id": 8,
            "name": "임꺽정",
            "company": "digicap",
            "date": "2024-07-29T15:30:20+0900",
            //---v1 구매 요청 응답 정보와 동일 --------------
            "purchases_type": 0,
            "purchases": [
                {
                    "category": 100,
                    "code": 1,
                    "price": 1000,
                    "type": "HOT",
                    "size": "REGULAR",
                    "count": 1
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
    ]
}
```

***
### 주문 취소 요청(Client->Server)
주문을 취소한다.
 * 대기 중인 주문 취소
 * 완료된 주문 취소(취소 대상을 완료 시킨 케이스
```http
ws /api/complete/order/{receipt_id}
```

#### Request Parameter
> 

**Name**  |**Type** |**Description**
----------|---------|---------------
`receipt_handle`|String|**필수**. 대기열 처리에 사용
`receipt_id`|integer|**필수**. url와 body에 설정
`rfid`|String|**필수**.
`completed`|boolean|**필수**. 대기/완료 중인 주문의 구분

### Request Body
```
Content-Type: application/json; charset=utf-8

{
  "receipt_handle": "AQEBvEzfH4cDIMZYOK+U7GDXiAovIOmyfuw1LQPxc/HpmX1Fq8qgLuiY+fmw+wiY53RyxoCHnBeFovAR/ubTwI0BVs4YLnYbIKV78O12GYIGIHZ6vBs5OcqoEvvzfWLWX65yyfodiBpIYlcqVFohEBMROMHk6bNXk+XSJY170+rydCSqAqsK3+zhVKh8SNaarEJlRLuOFvo2HpP1KaEOi7nWd3R9DwCVzt30jRd3RwryZiVMFyPCUoCLk4eEXcVCZgq4cVw8OdEljGYDkeStcycIt4o4GaqugHC/8tWrA5szxGc=",
  "receipt_id": "13",
  "rfid": "e8fcbceae80a396147347c3051a6cce0884e457e90929699d4de5713ff287d24",
  "completed": false
}
```

#### Response Example
> 구매 취소 요청 API(V1) 응답을 그대로 전달
```json
HTTP/1.1 200 OK

{
  "receipt_id": 7,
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
