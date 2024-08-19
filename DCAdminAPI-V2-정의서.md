## Revision
|날자|내용|작성자|
|-|-|-
|2024-08-19| 등록된 회사 목록 조회 API 추가|명성|
|2024-08-16| 비밀번호(휴대전화) 확인용 API 추가|명성|
|2024-08-05| Admin API 정리|명성|
|2024-08-01| Admin API 정리 및 수정범위 작성|명성|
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
http://IP:PORT/api/companies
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
  * [사용자 등록](https://github.com/DCBlockV2/Documentation/wiki/DCAdminAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%93%B1%EB%A1%9D)
  * [사용자 수정](https://github.com/DCBlockV2/Documentation/wiki/DCAdminAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%88%98%EC%A0%95)
  * [사용자 삭제](https://github.com/DCBlockV2/Documentation/wiki/DCAdminAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%82%AD%EC%A0%9C)
  * [사용자 휴대폰번호 확인](https://github.com/DCBlockV2/Documentation/wiki/DCAdminAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%82%AC%EC%9A%A9%EC%9E%90-%ED%9C%B4%EB%8C%80%ED%8F%B0%EB%B2%88%ED%98%B8-%ED%99%95%EC%9D%B8)
  * [등록된 회사 목록 조회](https://github.com/DCBlockV2/Documentation/wiki/DCAdminAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EB%93%B1%EB%A1%9D%EB%90%9C-%ED%9A%8C%EC%82%AC-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C)
  * [사용자의 상세 정산 조회](https://github.com/DCBlockV2/Documentation/wiki/DCAdminAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%82%AC%EC%9A%A9%EC%9E%90%EC%9D%98-%EC%83%81%EC%84%B8-%EC%A0%95%EC%82%B0-%EC%A1%B0%ED%9A%8C)
  * [월말 정산 목록 조회](https://github.com/DCBlockV2/Documentation/wiki/DCAdminAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%A0%95%EC%82%B0-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C)
  * [손님결제 정산 금액 조회](https://github.com/DCBlockV2/Documentation/wiki/DCAdminAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%86%90%EB%8B%98%EA%B2%B0%EC%A0%9C-%EC%A0%95%EC%82%B0-%EA%B8%88%EC%95%A1-%EC%A1%B0%ED%9A%8C)
  * [손님결제 정산 목록 조회](https://github.com/DCBlockV2/Documentation/wiki/DCAdminAPI-V2-%EC%A0%95%EC%9D%98%EC%84%9C#%EC%86%90%EB%8B%98%EA%B2%B0%EC%A0%9C-%EC%A0%95%EC%82%B0-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C)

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

***
### 사용자 삭제
특정 사용자를 삭제한다

```http
DELETE /api/users/{index}
```

#### Request Parameter
키|설명|타입
|-|-|-
index|사용자의 PK인 index 값|string

***
### 사용자 휴대폰번호 확인
사용자의 휴대폰번호를 입력값과 같은지 확인한다

```http
GET /api/users/auth/password?employeeid={employeeid}&last_phone_number={last_phone_number}
```

#### Parameter

**Name**    |**Type** |**Description**
------------|---------|---------------
`employeeid`    |String|**필수**. 사용자 Employee ID
`last_phone_number`     |String|**필수**. 사용자 휴대폰번호 뒷자리 4자리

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
###  등록된 회사 목록 조회
> 현재 DB 내 등록된 회사 목록을 조회한다. (사용자 등록 및 수정 시 DB에 등록된 회사 사용)
```http
GET /api/companies
```

#### Response Body
```http
HTTP/1.1 200 OK

[
    {
        "index": 1,
        "name_en": "digicap",
        "name_kr": "디지캡",
        "reg_date": 1546597516889,
        "update_date": 1546597516889,
        "code": 1,
        "prefix_code": "DC"
    },
    {
        "index": 2,
        "name_en": "covision",
        "name_kr": "코비전",
        "reg_date": 1546597527859,
        "update_date": 1546597527859,
        "code": 2,
        "prefix_code": "CV"
    },
    {
        "index": 3,
        "name_en": "dreamsecurity",
        "name_kr": "드림시큐리티",
        "reg_date": 1722562788512,
        "update_date": 1722562788512,
        "code": 3,
        "prefix_code": "DS"
    }
]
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