## Revision
|날자|내용|작성자|
|-|-|-
|2024-07-23|- Kiosk 시나리오 추가<br>- 영수증 번호 요청 V2 API<br>- 얼굴인증 V2 API 추가|정병옥|
|2024-07-24|- Secuface USB 연동 방식 결정<br>- Kiosk 시나리오 반영<br>- 수정/신규API 없음|정병옥|
|2024-07-26|- 구매 주문 V2 API 추가 | 정병옥 |
|2024-07-26|- 영수증 번호 요청 API 업데이트 (employeeid 추가) | 정병옥 |
|2024-07-26|- 구매 취소 요청 API 업데이트 (employeeid 추가) | 정병옥 |
|2024-07-26|- 누적 총액 요청 API 업데이트 (employeeid 추가) | 정병옥 |
|2024-07-26|- 일회용 구매목록 URI 생성 요청 API 업데이트 (employeeid 추가) | 정병옥 |
|2024-08-06|- 신규 API 추가 <br>- 제조 대기 중 취소<br>- ~제조 접수 시 Queue 적재~ (구매등록 V2 에서 호출) | 명성 |
|2024-08-08|- 신규 API 추가 <br>- 사용자 비밀번호 확인| 명성 |
|2024-08-09|- 사용자 비밀번호 확인 API 주소 변경 <br>- ~/users/check_pwd~ -> /users/auth/password | 명성 |
|2024-08-09|- 사용자 비밀번호 확인 API 파라미터 변경 <br>- ~password~ -> last_phone_number | 명성 |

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
* Caffe Server API URL 구조는 IP:PORT/api/caffe/{상세URL} 이다.
```
http://IP:PORT/api/caffe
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


## 시나리오1. 음료 주문 / 영수증 프린터 방식
**V2 변경 내역**
* 얼굴 인증 추가로 인한 변경되는 API 없음
* 얼굴 인증 결과를 디바이스의 USB 통신으로 사번(5)을 수신함

```
- RFCardID와 직원ID 2개를 사용
- ID는 Decimal-String Format
- 직원ID Lenth = 5
- 서버에서는 SHA256(ID) 20byte로 사용함
- 관리자 페이지에서도 20byte 해쉬문자열 표시됨
- WebAdmin에서 등록할때도 UI에서 사용자명, 5자리 ID를 입력하고 저장될 때는 SHA256(ID)로 저장됨
```


```mermaid
sequenceDiagram
    actor Emploee as 직원
    participant Kiosk as 키오스크
    participant Printer as 영수증 프린터
    participant RFReader as RF리더기 (USB)
    participant Device as SecuFace-Device (USB)
    participant DCCaffeAPI as 까페API


    

    Note over Emploee: AS-IS 음료 주문 시나리오   
    Emploee->>+RFReader: RFCard 터치
    RFReader-->>-Kiosk: RFID 전송 (USB)
    Kiosk->>Kiosk: RFID 데이터 수신 (Decimal-String)

    activate DCCaffeAPI
    Kiosk->>+DCCaffeAPI: 영수증 번호 요청 {rfid}
    DCCaffeAPI-->>-Kiosk: 영수증 번호 응답 {receipt_id, name, company, date}
    Kiosk->>+DCCaffeAPI: 메뉴 목록 조회
    DCCaffeAPI-->>-Kiosk: 메뉴 목록 응답
    deactivate DCCaffeAPI

    Emploee->>+Kiosk: 메뉴선택
    Kiosk->>+DCCaffeAPI: 구매요청 (주문내역)
    DCCaffeAPI-->>-Kiosk: 구매요청응답 (총결제 금액)



    Note over Emploee: TO-BE 음료 주문 시나오
    
    activate Kiosk
    Emploee->>+Kiosk: (인증 방식 선택 화면) 얼굴 인증 방식 선택
    deactivate Kiosk



    activate DCCaffeAPI
        alt is V2 얼굴인증
            rect rgb(191, 223, 255) 
                Emploee->>+Device: 얼굴 인식            
                Device->>Device: 얼굴 인증 처리 (사전에 서버랑 데이터 동기화 완료)
                Device-->>-Kiosk: 직원 ID 전달 (USB 인터페이스)
            end

        else is V1 RFID 인증
            rect rgb(255, 236, 161)
                Emploee->>+RFReader: RFCard 터치
                RFReader-->>-Kiosk: RFID 전송 (USB 인터페이스)
                Kiosk->>Kiosk: RFID 데이터 수신 (Decimal-String)
            end
        end

        Kiosk->>+DCCaffeAPI: 영수증 번호 요청 {rfid}
        DCCaffeAPI-->>-Kiosk: 영수증 번호 응답 {receipt_id, name, company, date}    
        Kiosk->>+DCCaffeAPI: 메뉴 목록 조회
        DCCaffeAPI-->>-Kiosk: 메뉴 목록 응답
    deactivate DCCaffeAPI
    
    Emploee->>+Kiosk: 메뉴선택
    rect rgb(255, 236, 161)
        Note over Kiosk: V1 영수증 출력 방식
        Kiosk->>+DCCaffeAPI: 구매요청 (주문내역)
        DCCaffeAPI-->>-Kiosk: 구매요청응답 (총결제 금액)    
        Kiosk ->>+Printer: 영수증 출력
        Note over Printer: 끝.
    end
```


## 시나리오2. 음료 주문 / Kitchen Display 방식
**V2 변경 내역**
* 주문 등록 V2 - CaffeAPI /purchases/purchase/register/{receipt_id}
* 주문 처리 완료 V2 - KitchenAPI /orders/complete/{receipt_id}

```mermaid
sequenceDiagram
    actor Customer as 손님
    participant Kiosk as 키오스크
    participant DCCaffeAPI as 까페API
    participant SQS as 메시지큐
    participant kitchenAPI as 주방API
    participant kitchenDisplay as 주방 디스플레이
    
    


    




    Note over Customer: AS-IS 음료 주문 시나리오   

    activate DCCaffeAPI
    Kiosk->>+DCCaffeAPI: 영수증 번호 요청 {rfid}
    DCCaffeAPI-->>-Kiosk: 영수증 번호 응답 {receipt_id, name, company, date}
    Kiosk->>+DCCaffeAPI: 메뉴 목록 조회
    DCCaffeAPI-->>-Kiosk: 메뉴 목록 응답
    deactivate DCCaffeAPI

    Customer->>+Kiosk: 메뉴선택/완료 클릭
    rect rgb(255, 236, 161)        
    Note over Kiosk,DCCaffeAPI: (주문 등록V2) = 구매요청 api request/response 동일
    Kiosk->>+DCCaffeAPI: (구매 주문V2) /purchases/purchase/register/{receipt_id}
    DCCaffeAPI->>+SQS: 메시지큐에 주문 저장 {이름,품목정보,receipt_id}
    DCCaffeAPI-->>-Kiosk: (구매 주V2) 응답 -> 화면에 구매 정보 출력 (손님 할일 끝.)
    end
    
    SQS->>+kitchenAPI: 주문 수신
    kitchenAPI->>+kitchenDisplay: WSS로 주문정보 전
    
    rect rgb(255, 236, 161)    
    kitchenDisplay-->>-kitchenAPI: 주문 처리 완료, /orders/complete/{receipt_id}
    end

    kitchenAPI -->>- DCCaffeAPI: (구매 요청V1), /purchases/purchase/receipt/{receipt_id}
    DCCaffeAPI->>+ kitchenAPI: (구매요청응답V1)
    Note over kitchenAPI: 끝.
```

## API 목록
* Caffe(키오스크)에서 필요한 API
  * [메뉴 목록 조회](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EB%A9%94%EB%89%B4-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [영수증 번호 요청 (업데이트)](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%98%81%EC%88%98%EC%A6%9D-%EB%B2%88%ED%98%B8-%EC%9A%94%EC%B2%AD-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [구매 요청](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EA%B5%AC%EB%A7%A4-%EC%9A%94%EC%B2%AD) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [구매 주문 V2](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EA%B5%AC%EB%A7%A4-%EC%A3%BC%EB%AC%B8-v2)
  * [구매 취소 요청 (업데이트)](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EA%B5%AC%EB%A7%A4-%EC%B7%A8%EC%86%8C-%EC%9A%94%EC%B2%AD-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [누적 총액 요청 (업데이트)](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EB%88%84%EC%A0%81-%EC%B4%9D%EC%95%A1-%EC%9A%94%EC%B2%AD-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [일회용 구매목록 URI 생성 요청 (업데이트)](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%9D%BC%ED%9A%8C%EC%9A%A9-%EA%B5%AC%EB%A7%A4%EB%AA%A9%EB%A1%9D-uri-%EC%83%9D%EC%84%B1-%EC%9A%94%EC%B2%AD-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [일회용 구매목록 URI를 이용한 내역 조회](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%9D%BC%ED%9A%8C%EC%9A%A9-%EA%B5%AC%EB%A7%A4%EB%AA%A9%EB%A1%9D-uri%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EB%82%B4%EC%97%AD-%EC%A1%B0%ED%9A%8C) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [사용자 비밀번호 확인](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8-%ED%99%95%EC%9D%B8)



* 백오피스에서 필요한 Caffe API
  * [카테고리 목록 조회](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [카테고리 삭제](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EC%82%AD%EC%A0%9C) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [카테고리 추가](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EC%B6%94%EA%B0%80) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [카테고리 수정](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EC%88%98%EC%A0%95) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [메뉴 삭제](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EB%A9%94%EB%89%B4-%EC%82%AD%EC%A0%9C) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [메뉴 추가](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EB%A9%94%EB%89%B4-%EC%B6%94%EA%B0%80) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [메뉴 수정](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EB%A9%94%EB%89%B4-%EC%88%98%EC%A0%95) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [구매 취소 목록 조회](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EA%B5%AC%EB%A7%A4-%EC%B7%A8%EC%86%8C-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [사용자 구매 목록 조회](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%82%AC%EC%9A%A9%EC%9E%90-%EA%B5%AC%EB%A7%A4-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [정산 목록 조회](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%A0%95%EC%82%B0-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [사용자의 상세 정산 조회](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%82%AC%EC%9A%A9%EC%9E%90%EC%9D%98-%EC%83%81%EC%84%B8-%EC%A0%95%EC%82%B0-%EC%A1%B0%ED%9A%8C)![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [손님결제 정산 금액 조회](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%86%90%EB%8B%98%EA%B2%B0%EC%A0%9C-%EC%A0%95%EC%82%B0-%EA%B8%88%EC%95%A1-%EC%A1%B0%ED%9A%8C)![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [손님결제 정산 목록 조회](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%86%90%EB%8B%98%EA%B2%B0%EC%A0%9C-%EC%A0%95%EC%82%B0-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C)![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [구매 취소 승인](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EA%B5%AC%EB%A7%A4-%EC%B7%A8%EC%86%8C-%EC%8A%B9%EC%9D%B8%EB%B0%B1%EC%98%A4%ED%94%BC%EC%8A%A4%EC%97%90%EC%84%9C%EB%A7%8C-%EA%B0%80%EB%8A%A5) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
* deprecated
  * ~[사용자 정보 조회](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C-deprecated)~




* 주방 디스플레이에서 필요한 Caffe API (삭제)
  * ~[주문 취소 V2 API(신규)](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%A3%BC%EB%AC%B8-%EC%B7%A8%EC%86%8C)~



***
### 메뉴 목록 조회
카페에서 제공하는 모든 메뉴의 목록을 조회한다.
```http
GET /menus
```
#### Response Example

키      |설명         |타입
--------|------------|-------
category|카테고리 코드|integer
code    |메뉴 코드    |integer

```json
HTTP/1.1 200 OK

{
  "Coffee": [
    {
      "category": 100,
      "code": 1,
      "name_en": "americano",
      "name_kr": "아메리카노",
      "price": 2500,
      "type": "HOT",
      "size": "REGULAR",
      "event_name": "",
      "discounts": {
        "digicap": 1000,
        "covision": 0
      }
    },
    {
      "category": 100,
      "code": 1,
      "name_en": "latte",
      "name_kr": "라떼",
      "price": 2500,
      "type": "HOT",
      "size": "REGULAR",
      "event_name": "",
      "discounts": {
        "digicap": 1000,
        "covision": 0
      }      
    }
  ],
  "Tea": [
    {
      "category": 100,
      "code": 1,
      "name_en": "Green Tea",
      "name_kr": "녹차",
      "price": 2500,
      "type": "HOT",
      "size": "REGULAR",
      "event_name": "",
      "discounts": {}      
    },
    {
      "category": 100,
      "code": 1,
      "name_en": "Luisbos",
      "name_kr": "루이보스",
      "price": 2500,
      "type": "HOT",
      "size": "REGULAR",
      "event_name": "",
      "discounts": {}      
    }
  ]
}
```



***
### 영수증 번호 요청 (업데이트)
구매를 위한 영수증 번호를 요청한다. 

**RFCard ID값 변환 규칙**
> ID (Decimal): 
> 3399775588
>
> rfid with SHA256 (String): 
> 665912DA70E7989D466A98AAE10DE30260DD51AB380643026DF25646EB94264B

**Employee ID값 변환 규칙**
> ID (Decimal): 
> 12345
>
> EmployeeId with SHA256 (String): 
> 5994471abb01112afcc18159f6cc74b4f511b99806da59b3caf5a9c173cacfc5

```http
POST /purchases/purchase/receipt/id
```
#### Request Body

키  |설명                                  |타입
----|--------------------------------------|-
rfid|rfid 정수 값을 sha256() 해쉬 코드 문자열|string
employeeid|employeeid정수 값을 sha256() 해쉬 코드 문자열|string

```http
Content-Type: application/json; charset=utf-8

{
  "rfid": "e8fcbceae80a396147347c3051a6cce0884e457e90929699d4de5713ff287d24",
     or
  "employeeid": "5994471abb01112afcc18159f6cc74b4f511b99806da59b3caf5a9c173cacfc5",
}
```
#### Response Body
```http
HTTP/1.1 200 OK

{
  "receipt_id": 7,
  "name": "홍길동",
  "company": "digicap",
  "date": "2018-11-12T14:30:20+0900"
}
```





***
### 구매 요청
 구매를 요청한다. (구매가 바로 완료 처리됨) <br>-> 영수증 프린터에서 영수증 출력이 성공하면 구매 절차가 완료됨.
```http
POST /purchases/purchase/receipt/{receipt_id}
```
#### Request Body
Key          |Type |Description
-------------|-----|----------------------
purchase_type|int  |0: ~월말구매~ 급여공제, 1: 손님구매

```http
Content-Type: application/json; charset=utf-8

{
  "purchase_type": 0,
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
}
```
#### Response Body
```http
HTTP/1.1 200 OK

{
  "total_price": 25000,
  "total_dc_price": 15000,
  "purchased_date": "2018-11-12T13:12:12+0900"
}
```


***
### 구매 주문 V2
 구매를 등록한다. (구매가 완료된 상태가 아님) 
 <br>-> 구매 정보가 Kitchen Display로 전달되고,
 <br>-> Kitchen Display에서 주문 정보를 완료 클릭하면 Kitchen Display에서 CaffeAPI로 'POST /purchases/purchase/receipt/{receipt_id}' 호출되고 완료됨.

```http
POST /purchases/purchase/receipt/{receipt_id}/order
```
#### Request Body
Key          |Type |Description
-------------|-----|----------------------
purchase_type|int  |0: ~월말구매~ 급여공제, 1: 손님구매

```http
Content-Type: application/json; charset=utf-8

{
   "rfid":"hashed value",
   "employeeid":"hashed value",
   "receipt_id":7,
   "name":"홍길동",
   "company":"digicap",
   "date":"2018-11-12T14:30:20+0900",
   "purchase_type":0,
   "purchases":[
      {
         "category":100,
         "code":1,
         "price":1000,
         "type":"HOT",
         "size":"REGULAR",
         "count":5
      },
      {
         "category":200,
         "code":8,
         "price":1500,
         "type":"HOT",
         "size":"REGULAR",
         "count":1
      }
   ]
}
```
#### Response Body
```http
HTTP/1.1 200 OK

{
  "total_price": 25000,
  "total_dc_price": 15000,
  "purchased_date": "2018-11-12T13:12:12+0900"
}
```


***
### 메세지 큐에 저장하는 주문 데이터 포멧
DCCaffeAPI는 주문 정보를 SQS 메시지큐에 삽입한다.<br>
아래 메시지가 정보가 DCCaffeAPI -> SQS -> KitchenAPI -> KitchenDisplay -> 기존 영수증과 동일하게 UI로 화면에 출력

![](https://github.com/DCBlock/Documentation/blob/master/images/receipt.png?raw=true)

```json
{
---v1 영수증 번호 요청 응답 정보와 동일--------
   "receipt_id":7,
   "name":"홍길동",
   "company":"digicap",
   "date":"2018-11-12T14:30:20+0900",
---v1 구매 요청 응답 정보와 동일 --------------
   "purchase_type":0,
   "purchases":[
      {
         "category":100,
         "code":1,
         "price":1000,
         "type":"HOT",
         "size":"REGULAR",
         "count":5
      },
      {
         "category":200,
         "code":8,
         "price":1500,
         "type":"HOT",
         "size":"REGULAR",
         "count":1
      }
   ]
}
```


***
### 구매 취소 요청 (업데이트)
요청한 구매에 대해 취소를 요청한다.
```http
PATCH /purchases/purchase/receipt/{receipt_id}/cancel
```
#### Parameter
Name       |Type   |Description
-----------|-------|-----------------------------------
receipt_id |integer| **필수**. 영수증 id
#### Request Body
```http
Content-Type: application/json; charset=utf-8

{
  "rfid": "e8fcbceae80a396147347c3051a6cce0884e457e90929699d4de5713ff287d24"
    or
  "employeeid": "5994471abb01112afcc18159f6cc74b4f511b99806da59b3caf5a9c173cacfc5"
}
```
#### Response Body
```http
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
***
### 구매 취소 승인(백오피스에서만 가능)
사용자가 구매 취소를 요청에 대해 승인한다. 
```http
PATCH /purchases/purchase/receipt/{receipt_id}/cancel-approval?purchaseDate=1543810399
```
#### Parameter
Name         |Type     |Description
-------------|---------|-----------------------------------
receipt_id   |integer  |**필수**. 영수증 id
purchaseDate |timestamp|**필수**. 구매한 날짜 [Unix Timestam](https://www.epochconverter.com)
#### Response Body
```http
HTTP/1.1 200 OK

{
  "purchase_canceleds": [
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
### 사용자 비밀번호 확인
키오스크에서 얼굴 인증 방식일 경우에 해당한다.
사용자의 ID와 사용자가 입력한 비밀번호가 일치하는지 확인한다.
- 기존 password 사용에서 휴대폰번호 뒷자리 4자리로 파라미터 변경

```http
POST /api/caffe/users/auth/password
```

#### Request Body
```json
{
    "employeeid": "142cdaaa8ab744ede4064b9fb46eed945a3837ac6161f0d7187b78b4cc9cb08b",
    "last_phone_number": "0830"
}
```

#### Response Body
```http
HTTP/1.1 200 OK

// 사용자 조회 성공 시
{
    "code": 200,
    "reason": "success"
}

// 사용자 조회 실패 시 (employeeid 조회 실패)
{
    "code": 404,
    "reason": "can't find user"
}

// 사용자 조회 실패 시 (비밀번호 잘못입력)
{
    "code": 401,
    "reason": "password is wrong"
}

```

***
### 사용자 정보 조회 (Deprecated)
사용자의 정보를 조회한다.
```http
GET /users
```
#### Parameter
필수 파라미터 중에 한개만 사용.

**Name**|**Type**|**Description**
--------|--------|---------------
`rfid`  | string | **필수**. 검색하려는 사용자의 rfid
`email` | string | **필수**. 검색하려는 사용자의 email

#### Example
rfid가 `1234567890` 사용자를 조회하는 URL은 다음과 같다.
```http
http://IP:PORT/api/caffe/users?rfid=e8fcbceae80a396147347c3051a6cce0884e457e90929699d4de5713ff287d24
```
email이 `hong@digicap.com` 사용자를 조회하는 URL은 다음과 같다.
```http
http://IP:PORT/api/caffe/users?email=hong@digicap.com
```
#### Response Example
```http
HTTP/1.1 200 OK

{
  "index": 7,
  "name": "홍길동",
  "email": "hong@digicap.com",
  "company": "digicap",
  "leave": false
}
```

***

### 카테고리 목록 조회
카페에서 제공하는 카테고리 목록을 조회한다.
```http
GET /categories
```
#### Response Example
```http
HTTP/1.1 200 OK

[
    {
        "name": "Coffee",
        "order": 0,
        "code": 100
    },
    {
        "name": "Tea",
        "order": 1,
        "code": 200
    },
    {
        "name": "Drink",
        "order": 2,
        "code": 300
    }
]
```

***

### 일회용 구매목록 URI 생성 요청 (업데이트)
사용자가 본인의 구매목록을 확인하기 위한 일회용 URI 를 생성한다
```http
POST /purchases/temporary
```
#### Request Body
> purchase_before < X < purchase_after
```http
Content-Type: application/json; charset=utf-8
{
  "rfid": "SHA256(1111122222)" or "employeeid": "5994471abb01112afcc18159f6cc74b4f511b99806da59b3caf5a9c173cacfc5",
  "purchase_before": 1541691917,
  "purchase_after": 1544037517
}
```
#### Response Body
```http
HTTP/1.1 200 OK

{
  "uri": "http://10.51.6.20:8080/my_order/5a2f82dd-5218-4fb9-8f51-2503314c83b3"
}
```

***

### 일회용 구매목록 URI를 이용한 내역 조회
일회성 키를 이용하여 구매목록을 조회한다.
```http
GET /purchases/temporary/{onetime_id}
예시) GET /purchases/temporary/5a2f82dd-5218-4fb9-8f51-2503314c83b3
```
#### Parameter
```
```

#### Response Body
```http
HTTP/1.1 200 OK

{
  "name": "홍길동",
  "total": 6000,
  "dc_total": 0,
  "purchases": [
    {
      "code": 1,
      "price": 3300,
      "dc_price": 0,
      "type": "HOT",
      "size": "REGULAR",
      "count": 5,
      "menu_name_kr": "카라멜 마끼아또",
      "purchase_type": 0,
      "purchase_date": 1546245139,
      "cancel_date": 0,
      "canceled_date": 0,
      "receipt_status": 0
    },
    {
      "code": 8,
      "price": 3000,
      "dc_price": 0,
      "type": "HOT",
      "size": "REGULAR",
      "count": 1,
      "menu_name_kr": "인디안 차이라떼",
      "purchase_type": 1,
      "purchase_date": 1546245139,
      "cancel_date": 0,
      "canceled_date": 0,
      "receipt_status": 0
    }
  ]
}
```

***

### 카테고리 삭제   
카페에서 카테고리를 삭제한다.
```http
DELETE /categories/{code}
```
#### Response Body
```http
HTTP/1.1 200 OK

{
  "name": "한글메뉴",
  "code": 800,
  "order": 7
}
```

***

### 카테고리 추가   
카테고리를 추가한다.
```http
POST /categories
```
#### Request Body
```http
Content-Type: application/json; charset=utf-8

{
  "name": "Coffee"
}
```
#### Response Body
```http
HTTP/1.1 200 OK

{
  "name": "Coffee",
  "code": 24,
  "order": 9
}
```

***

### 메뉴 삭제   
카페에서 제공하는 메뉴를 삭제한다.
```http
DELETE /menus/{category}/{code}
```
#### Response Body
```http
HTTP/1.1 200 OK

{}
```

***

### 메뉴 추가   
카페에서 제공하는 메뉴를 추가한다.
```http
POST /menus
```
#### Request Body
```http
Content-Type: application/json; charset=utf-8

{
  "category": 100,
  "name_kr": "에스프레소",
  "name_en": "espreso",
  "price": 2500,
  "type": "HOT",
  "size": "REGULAR",
  "event_name": "",
  "discounts": {
    "digicap": 2000,
    "covision": 0
  }
}
```
#### Response Body
```http
HTTP/1.1 200 OK

{
    "category": 600,
    "code": 40,
    "order": 2,
    "name_en": "taro",
    "name_kr": "타로",
    "price": 3300,
    "dc_digicap": -1,
    "dc_covision": -1,
    "opt_size": 0,
    "opt_type": 1,
    "event_name": "",
    "index": 79,
    "discounts": {
        "digicap": 2000,
        "covision": 0
    }
}
```

***

### 카테고리 수정   
카페에서 제공하는 카테고리를 수정한다. 수정으로 삭제, 추가 기능을 제공하지 않는다. 만약 7개의 카테고리가 있는 상태에서 8개 혹은 6개로 수정은 불가능하다. 수정은 존재하는 카테고리의 "name", "order" 만 수정가능하다. order는 동일한 값을 설정할 수 없다.
```http
PATCH /categories
```
#### Request Body
```http
Content-Type: application/json; charset=utf-8

[
  {
    "name": "Coffee",
    "order": 0,
    "code": 100
  },
  {
    "name": "Tea",
    "order": 1,
    "code": 200
  },
  {
    "name": "Drink",
    "order": 2,
    "code": 300
  }
]
```
#### Response Body
```httpj
HTTP/1.1 200 OK

{}
```

***

### 메뉴 수정   
> 카페에서 제공하는 메뉴를 수정한다. 수정으로 삭제, 추가 기능을 제공하지 않는다. 

> 특정 카테고리에 속한 모든 메뉴를 한번에 처리한다. 

> 수정 기능은 기존의 메뉴에서 "name_en", "name_kr", "price", "order", "opt_size", "opt_type", "discounts" 만 수정가능하다. 

> order는 동일한 값을 설정할 수 없다. 

> 메뉴의 카테고리 이동 기능도 제공하지 않음.
```http
PATCH /menus/{category}
```
#### Request Body
```http
Content-Type: application/json; charset=utf-8

[
  {
    "order": 0,
    "code": 1,
    "name_en": "americano",
    "name_kr": "아메리카노",
    "price": 2500,
    "type": "HOT",
    "size": "REGULAR",
    "event_name": "",
    "discounts": {
      "digicap": 1500,
      "covision": 0
    }
  },
  {
    "order": 1,
    "code": 2,
    "name_en": "americano latte",
    "name_kr": "아메리카노 라떼",
    "price": 3500,
    "type": "HOT",
    "size": "REGULAR",
    "event_name": "",
    "discounts": {
      "digicap": 1500,
      "covision": 0
    }
  }
]
```
#### Response Body
```http
HTTP/1.1 200 OK

{}
```

***

### 누적 총액 요청 (업데이트)
> 사용자가 일정 기간 동안 구매한 총액, 할인된 금액 정보를 요청한다.

```http
GET /purchases/purchase/rfid/e8fcbceae80a396147347c3051a6cce0884e457e90929699d4de5713ff287d24?purchaseBefore=1543372000&purchaseAfter=1543372880
```

```http
GET /purchases/purchase/employeeid/5994471abb01112afcc18159f6cc74b4f511b99806da59b3caf5a9c173cacfc5?purchaseBefore=1543372000&purchaseAfter=1543372880
```

#### Parameter
> 날짜 조회 적용 예시: purchaseBefore <= reg_date <= purchaseAfter

**Name**        |**Type** |**Description**
----------------|---------|---------------
`purchaseBefore`|timestamp|**필수**. Unix Timestamp [https://www.epochconverter.com](https://www.epochconverter.com)
`purchaseAfter` |timestamp|**필수**. Unix Timestamp [https://www.epochconverter.com](https://www.epochconverter.com)

#### Response Body
```httpj
HTTP/1.1 200 OK

{
  "name": "홍길동",
  "total_price": 25000,
  "total_dc_price": 15000
}
```
*** 
### 구매 취소 목록 조회
> 특정기간(before < X < after) 동안 구매취소요청 목록을 조회한다.

```http
GET /purchases/purchase/search?before=1545004800&after=1545058800&filter=3&company=digicap&per_page=10&page=1
```

#### Parameter
> 날짜 조회 적용 예시: before <= 대상<= after

**Name**  |**Type** |**Description**
----------|---------|---------------
`after`   |timestamp|**필수**. Unix Timestamp [https://www.epochconverter.com](https://www.epochconverter.com)
`before`  |timestamp|**필수**. Unix Timestamp [https://www.epochconverter.com](https://www.epochconverter.com)
`filter`  |integer  |**필수**. 3:구매취소요청&구매취소완료
`company` |string   | **옵션** 해당 값이 없다면 모든 회사가 대상 ex) company=digicap / company=covision
`page`    |integer  |**필수**. 출력하려는 페이지 번호. 1부터 사용 가능
`per_page`|integer  |**필수**. 한 페이지의 최대 레코드 수(10 ~ 50)

#### Response Body
```http
HTTP/1.1 200 OK

{
  "total_pages": 100,
  "lists": [
    {
      "date": 1544437417,
      "receipt_id": 7,
      "name": "슈퍼맨",
      "menu_name_kr": "에스프레소",
      "price": 2500,
      "dc_price": 0,
      "type": "HOT",
      "size": "REGULAR",
      "count": 5,
      "receipt_status": 1,
      "purchase_date": 1544437313,
      "cancel_date": 1544437417,
      "purchase_type": 0
    },
    {
      "date": 1544437417,
      "receipt_id": 7,
      "name": "슈퍼맨",
      "menu_name_kr": "인디안 차이라떼",
      "price": 3000,
      "dc_price": 0,
      "type": "HOT",
      "size": "REGULAR",
      "count": 1,
      "receipt_status": 1,
      "purchase_date": 1544437313,
      "cancel_date": 1544437417,
      "purchase_type": 1
    }
  ]
}
```
***

### 사용자 구매 목록 조회
> 특정기간(before < x after) 동안 특정 사용자의 구매 목록(내역)을 조회한다.

```http
GET /purchases/purchase/search?before=1545004800&after=1545058800&filter=-1&user_index=28&per_page=10&page=1
```

#### Parameter
> 날짜 조회 적용 예시: before <= 검색 대상<= after

**Name**    |**Type** |**Description**
------------|---------|---------------
`before`    |timestamp|**필수**. Unix Timestamp [https://www.epochconverter.com](https://www.epochconverter.com)
`after`     |timestamp|**필수**. Unix Timestamp [https://www.epochconverter.com](https://www.epochconverter.com)
`filter`    |integer  |**필수**. -1:전체
`user_index`|integer  |**필수**. 사용자의 Record Index
`page`      |integer  |**필수**. 출력하려는 페이지 번호. 1부터 사용 가능
`per_page`  |integer  |**필수**. 한 페이지의 최대 레코드 수(10 ~ 50)

#### Response Body
```http
HTTP/1.1 200 OK

{
  "total_pages": 100,
  "lists": [
    {
      "date": 1544437417,
      "receipt_id": 7,
      "name": "슈퍼맨",
      "menu_name_kr": "에스프레소",
      "price": 2500,
      "dc_price": 0,
      "type": "HOT",
      "size": "REGULAR",
      "count": 5,
      "receipt_status": 1,
      "purchase_date": 1544437313,
      "cancel_date": 1544437417,
      "purchase_type": 0
    },
    {
      "date": 1544437417,
      "receipt_id": 7,
      "name": "슈퍼맨",
      "menu_name_kr": "인디안 차이라떼",
      "price": 3000,
      "dc_price": 0,
      "type": "HOT",
      "size": "REGULAR",
      "count": 1,
      "receipt_status": 1,
      "purchase_date": 1544437313,
      "cancel_date": 1544437417,
      "purchase_type": 1
    }
  ]
}
```
***
###  사용자의 상세 정산 조회
> 조회기간 동안 특정 사용자가 구매한 목록과 합계 정산 금액을 조회한다.
```http
GET /settlement/report?before=1543590000&after=1546268399&user_index=12
```

#### Parameter
> 날짜 조회 적용 예시: before <= 조회 대상<= after

**Name**    |**Type** |**Description**
------------|---------|---------------
`before`    |timestamp|**필수**. Unix Timestamp [https://www.epochconverter.com](https://www.epochconverter.com)
`after`     |timestamp|**필수**. Unix Timestamp [https://www.epochconverter.com](https://www.epochconverter.com)
`user_index`|int      |**필수**. 사용자의 Record Index
`page`      |integer  |**필수**. 출력하려는 페이지 번호. 1부터 사용 가능
`per_page`  |integer  |**필수**. 한 페이지의 최대 레코드 수(10 ~ 50)

#### Response Body
```http
HTTP/1.1 200 OK

{
    "name": "슈퍼맨",
    "total_price": 12500,
    "total_dc_price": 5000,
    "total_pages": 10,
    "purchases": [
        {
            "date": 1544437417,
            "receipt_id": 7,
            "name": "아쿠아맨",
            "menu_name_kr": "에스프레소",
            "price": 2500,
            "dc_price": 1000,
            "type": "HOT",
            "size": "REGULAR",
            "count": 5,
            "receipt_status": 1,
            "purchase_date": 1544437313,
            "cancel_date": 1544437417,
            "purchase_type": 0
        }
    ]
}
```
***
###  정산 목록 조회
> 조회기간 동안 모든 사용자의 구매 목록에 대해 정산을 조회한다.
```http
GET /settlement/reports?before=1543590000&after=1546268399&company=digicap
```

#### Parameter
> 날짜 조회 적용 예시: before <= 조회 대상<= after

**Name**  |**Type** |**Description**
----------|---------|---------------
`before`  |timestamp|**필수**. Unix Timestamp [https://www.epochconverter.com](https://www.epochconverter.com)
`after`   |timestamp|**필수**. Unix Timestamp [https://www.epochconverter.com](https://www.epochconverter.com)
`company` |string   | **옵션** 해당 값이 없다면 모든 회사가 대상 ex) company=digicap / company=covision

#### Response Body
```http
HTTP/1.1 200 OK

[
  {
    "name": "서상호",
    "company": "digicap",
    "email": "shseo@digicaps.com",
    "total_price": 12500,
    "total_dc_price": 5000,
    "billing_amount": 7500,
    "user_record_index": 12
  },
  {
    "name": "슈퍼맨",
    "company": "digicap",
    "email": "superman@digicaps.com",
    "total_price": 10000,
    "total_dc_price": 5000,
    "billing_amount": 5000,
    "user_record_index": 28
  }
]
```

***
###  손님결제 정산 금액 조회

> 조회기간 동안 손님결제에 대한 정산을 금액을 조회한다. 손님결제 기능은 디지캡 직원만 사용 가능한 기능이다.

```http
GET /settlement/guests/amount?before=1543590000&after=1546268399&user_index=12
```

#### Parameter
> 날짜 조회 적용 예시: before <= 조회 대상<= after

**Name**    |**Type** |**Description**
------------|---------|---------------
`before`    |timestamp|**필수**. Unix Timestamp [https://www.epochconverter.com](https://www.epochconverter.com)
`after`     |timestamp|**필수**. Unix Timestamp [https://www.epochconverter.com](https://www.epochconverter.com)
`user_index`|integer  |**옵션**. 조회대상의 user_record_index

#### Response Body
```http
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8

{
  "name": "서상호", // user_index를 사용하지 않았다면 빈값("")
  "email": "shseo@digicaps.com", // user_index를 사용하지 않았다면 빈값("")
  "total_price": 100000, // 손님결재된 총금액
  "total_purchase_price": 90000, // 손님결재에서 구매된 금액
  "total_cancel_price": 5000, // 손님결재에서 구매취소 요청된 금액
  "total_canceled_price": 5000, // 손님결재에서 구매취소된 금액
  "total_count": 132, // 손님결재된 총껀수
  "total_purchase_count": 100, // 손님결재에서 구매된 껀수
  "total_cancel_count": 30, // 손님결재에서 구매취소 요청된 껀수
  "total_canceled_count": 2 // 손님결재에서 구매취소된 껀수
}
```

***
###  손님결제 정산 목록 조회

> 조회기간 동안 손님결제에 대한 정산 목록을 조회한다. 손님결제 기능은 디지캡 직원만 사용 가능한 기능이다.

```http
GET /settlement/guests?before=1543590000&after=1546268399&page=1&per_page=10&user_index=10
```

#### Parameter
> 날짜 조회 적용 예시: before <= 조회 대상<= after

**Name**    |**Type** |**Description**
------------|---------|---------------
`before`    |timestamp|**필수**. Unix Timestamp [https://www.epochconverter.com](https://www.epochconverter.com)
`after`     |timestamp|**필수**. Unix Timestamp [https://www.epochconverter.com](https://www.epochconverter.com)
`page`      |integer  |**필수**. 출력하려는 페이지 번호. 1부터 사용 가능
`per_page`  |integer  |**필수**. 한 페이지의 최대 레코드 수(10 ~ 50)
`user_index`|integer  |**옵션**. 조회대상의 user_record_index

#### Response Body
```http
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8

{
  "total_pages": 100,
  "lists": [
    {
      "date": 1544437417,
      "receipt_id": 7,
      "name": "아쿠아맨",
      "menu_name_kr": "에스프레소",
      "price": 2500,
      "dc_price": 1000,
      "type": "HOT",
      "size": "REGULAR",
      "count": 5,
      "receipt_status": 1,
      "purchase_date": 1544437313,
      "cancel_date": 1544437417,
      "purchase_type": 1
    }
  ]
}
```

***
### ~주문 취소 V2 (삭제됨)~

> 주문은 CaffeAPI가 MessageQueue에 넣고, KitchenAPI가 KitchenDisplay로 주문을 전달한다.

> 전달한 주문을 취소할 때는 KitchenAPI로만 주문을 취소하면 된다.

> ~메뉴에 대한 제조 대기 중 취소를 요청한다~

> ~구매 취소와 Request Body 및 Response 는 동일하다.~

```http
PATCH /purchases/purchase/receipt/{receipt_id}/order/cancel
```
#### Parameter
Name       |Type   |Description
-----------|-------|-----------------------------------
receipt_id |integer| **필수**. 영수증 id
#### Request Body
```http
Content-Type: application/json; charset=utf-8

{
  "rfid": "e8fcbceae80a396147347c3051a6cce0884e457e90929699d4de5713ff287d24"
    or
  "employeeid": "5994471abb01112afcc18159f6cc74b4f511b99806da59b3caf5a9c173cacfc5"
}
```
#### Response Body
```http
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