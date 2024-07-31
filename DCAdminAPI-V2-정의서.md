## 수정중

## Revision
|날자|내용|작성자|
|-|-|-
|2024-07-31| |명성|
|2024-07-30| Admin API v2 init|명성|

## API Version 
* [API Versioning 3가지 방법 - 참고 자료](https://restfulapi.net/versioning/)
* API Version은 Request Header에 다음과 같이 설정한다.

```
Accept: application/vnd.digicap.v2+json
```

## API Header
* API Request 시 Authorization 에 로그인 시 발급받은 Token 을 추가한다.
```
Authorization: {token}
Content-Type: application/json; charset=utf-8
```

## API URL 구조
* Admin API URL 구조는 IP:PORT/api/{상세URL} 이다.
```
http://IP:PORT/api/admin
http://IP:PORT/api/login
http://IP:PORT/api/users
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


## API 목록
* WebAdmin 에서 사용하는 Admin API
  * [사용자 등록](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EB%A9%94%EB%89%B4-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [사용자 정보 수정](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%98%81%EC%88%98%EC%A6%9D-%EB%B2%88%ED%98%B8-%EC%9A%94%EC%B2%AD-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [사용자 삭제](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EA%B5%AC%EB%A7%A4-%EC%9A%94%EC%B2%AD) ![](https://img.shields.io/badge/status-up-brightgreen.svg)
  * [월말공제정산 조회](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EA%B5%AC%EB%A7%A4-%EB%93%B1%EB%A1%9D-v2)
  * [손님결제정산 조회](https://github.com/DCBlockV2/Documentation/wiki/DCCaffeAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%9D%BC%ED%9A%8C%EC%9A%A9-%EA%B5%AC%EB%A7%A4%EB%AA%A9%EB%A1%9D-uri%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EB%82%B4%EC%97%AD-%EC%A1%B0%ED%9A%8C) ![](https://img.shields.io/badge/status-up-brightgreen.svg)


***
### 사용자 등록
신규 사용자를 등록한다.

```http
POST /api/users
```
#### Request Example

키|설명|타입|필수여부|비고
-|-|-|-|-
email|이메일|String|X|-
rfid|RFCard ID|String|부분필수(employeeId, rfid 둘 중 하나 필수)|SHA256
name|이름|String|X|-
company|회사명|String|X|-
leave|퇴사여부|String|X|-
employeeId|직원ID|String|부분필수(employeeId, rfid 둘 중 하나 필수)|SHA256

```json

{
    "email": "abcd@temp.com",
    "rfid": "6824e37ab647033cf200f578cf7dd2a7d265902a74fda283c334b19b0e2dd1b4", // rfid1 -> sha256
    "name": "명_성",
    "company": "DigiCAP",
    "leave": "false",
    "employeeId": "5015994471abb01112afcc18159f6cc74b4f511b99806da59b3caf5a9c173cacfc500" // 1234 -> sha256
}
```

***
### 사용자 수정
사용자의 정보를 수정한다

```http
PATCH /api/users/{index}
```

#### Request Parameter
키|설명|타입
|-|-|-
index|사용자의 PK인 index 값|string

#### Request Body
```json
{
    "email": "abcd@temp.com",
    "rfid": null, // rfid1 -> sha256
    // "rfid": "6824e37ab647033cf200f578cf7dd2a7d265902a74fda283c334b19b0e2dd1b4", // rfid1 -> sha256
    "name": "명_성",
    "company": "DigiCAP",
    "leave": "false",
    // "employeeId": null // 1234 -> sha256
    "employeeId": "f8638b979b2f4f793ddb6dbd197e0ee25a7a6ea32b0ae22f5e3c5d119d839e75" // 1234 -> sha256
}
```

수정중
--- 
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