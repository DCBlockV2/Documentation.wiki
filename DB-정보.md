# Database
접속 계정에 대한 정보는 보안항목이므로 Wiki에 기입하지 않는다.

> **※ 주의사항**  
> 테스트 및 상용서버에 연결은 반드시 Wireguard VPN을 이용해 접속 해야 한다.  
> 개별 접근을 위한 Wireguard conf 파일은 환경설정 시 관리자(미래성장사업팀장)에게 문의하여 받는다.  


## Version
`psql (PostgreSQL) 10.23 (Ubuntu 10.23-3.pgdg20.04+1)`

## ERD
### Admin
---
![image](https://github.com/user-attachments/assets/9fa65542-eb4a-4348-95f6-27341abf08c1)

### Secuface 도입에 따른 사번 / RFID 동시 사용을 위해 변경된 내용 (V1 -> V2)
<img width="880" alt="image" src="https://github.com/user-attachments/assets/54aef050-4c34-4283-9ac6-11d5f5af48db">

> 변경1. 기존 email + rfid 복합키로 사용하던 PK 를 Autoincrement 를 이용한 index 를 사용하도록 변경  
> 변경2. 사번 필드 (employeeid) 추가  
> 변경3. Nullable 한 필드 변경 (employeeid, rfid) => 디지캡도 추후 secuface 도입예정. 전사인원 전부 도입하기 전 RFID + 사번 둘 다 사용 가능하도록 없는부분 추가  
> 변경4. employee_id 필드의 uniq 제거 => RFID Card 분실 시 동일한 사번을 가진 사용자 중복 등록 필요(정산) 이후 제거하기 때문에 UNIQ 에 대한 이슈 있을 수 있음 (2024.07.31)   
> 변경5. 안면인식의 인식률 이슈에 따라 안면인식 -> 사번체크 시 입력된 비밀번호로 확인하는 과정을 추가. 이에따른 password 필드 추가
---

### Cafe
---
![image](https://github.com/user-attachments/assets/b4bc0c26-c9c4-42ea-b00c-bdc4e607f850)

![image](https://github.com/user-attachments/assets/0d2b9bf0-d148-4da6-b7d7-14e8bdf4b684)
---

### V2 변경점
Admin > Users 테이블
1. employeeid 컬럼 추가
2. 기존 rfid + email 로 사용하던 복합키 -> index 사용 PK 로 변경
3. password 필드 추가

Admin > Company 테이블
1. prefix_code 컬럼 추가