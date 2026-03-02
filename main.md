# MỤC LỤC
- [Mục 1: ESXi](#-mục-1-esxi)
- [Mục 2: VirtualBox](#-mục-2-virtualbox)


# 1. DBSAFER Enterprise là gì

DBSAFER Enterprise là một bộ giải pháp Database Access Control (DAC) và Privileged Access Management (PAM) do công ty PNPSECURE phát triển.

Nhiệm vụ chính của nó:

- Kiểm soát ai được truy cập database

- Kiểm soát truy cập bằng cách nào

- Kiểm soát SQL nào được phép chạy

- Audit toàn bộ hành vi truy cập DB

- Ngăn rò rỉ dữ liệu nhạy cảm

Ứng dụng trong:

- ngân hàng

- chính phủ

- doanh nghiệp lớn

- tổ chức có dữ liệu nhạy cảm

Mục tiêu chính: 

- chống rò rỉ dữ liệu 

- chống rủi ro bảo mật đến từ người bên trong tổ chức 

- đáp ứng các tiêu chuẩn 

    - PCI-DSS: Áp dụng cho hệ thống xử lý thẻ tín dụng

    - GDPR: Luật bảo vệ dữ liệu của EU

    - PIPA: Luật bảo vệ dữ liệu cá nhân tại Hàn Quốc. Do DBSAFER là sản phẩm Hàn Quốc nên được thiết kế để đáp ứng luật này

# 2. DBSAFER giải quyết vấn đề gì

Trong hệ thống doanh nghiệp, database thường là trung tâm lưu trữ dữ liệu quan trọng nhất của hệ thống:

- dữ liệu khách hàng

- dữ liệu tài chính

- dữ liệu giao dịch

- dữ liệu nội bộ

- ...

Tuy nhiên trong thực tế vận hành, việc kiểm soát truy cập database thường gặp nhiều vấn đề nghiêm trọng về bảo mật, audit và quản trị.

DBSAFER được thiết kế để giải quyết các vấn đề phổ biến sau:

## 2.1 Không biết chính xác ai thực sự truy cập database

Trong nhiều hệ thống doanh nghiệp, các ứng dụng hoặc đội ngũ kỹ thuật thường dùng chung tài khoản database.

Ví dụ:

Có các tài khoản sau:

```
db_admin
app_user
report_user
```

Một nhóm developer có thể cùng sử dụng tài khoản: `db_admin`

Hoặc application sử dụng chung account: `app_user`

Khi database ghi log truy cập, log thường chỉ hiển thị:

```
user=db_admin
```

Vấn đề ở đây là:

- Không thể xác định người thật sự thực hiện query.

- Không biết query được thực hiện từ máy nào.

- Không biết tool nào được sử dụng.

Trong môi trường doanh nghiệp có rất nhiều developer hoặc DBA, điều này gây ra rủi ro lớn vì:

- Không thể truy vết 

- Không thể điều tra khi có sự cố

- Không thể xác định trách nhiệm cá nhân

Ví dụ một trường hợp thực tế:

Một query nguy hiểm xuất hiện:

```
DELETE FROM transactions
```

Log chỉ ghi:

```
user=db_admin
```

Nhưng:

- có 10 người dùng account này

- không biết ai đã thực hiện query

DBSAFER giải quyết vấn đề này bằng cách:

- xác thực user ở gateway

- ghi nhận user identity

- ghi nhận IP

- ghi nhận tool sử dụng

- ghi nhận session ID

## 2.2 Developer hoặc user có thể truy cập trực tiếp database

Trong hệ thống enterprise, database thường có nhiều đường truy cập khác nhau.

Ví dụ các luồng truy cập phổ biến:

```
Application truy cập database: Application Server → Database
Developer truy cập trực tiếp từ PC: Developer PC → Database
Truy cập qua bastion server: Developer → Bastion Host → Database
Truy cập qua SSH vào DB server: Developer → SSH → DB Server → mysql / psql
Truy cập trực tiếp từ console: DB Server Console → Database CLI 
```

Như vậy database có thể bị truy cập từ nhiều nguồn. Điều này dẫn đến các vấn đề:

- Không thể kiểm soát tất cả đường truy cập database.

- Một user có thể bypass hệ thống kiểm soát bằng cách truy cập theo đường khác.

- Không thể áp dụng policy thống nhất cho tất cả truy cập database.

Ví dụ:

Một công ty cấm developer truy cập database production. Tuy nhiên developer có thể:

```
ssh db-server
mysql -uroot
```

→ truy cập trực tiếp database.

Database server thường không thể phát hiện được điều này.

DBSAFER giải quyết vấn đề này bằng cách:

1. đặt gateway trước database User → DBSAFER Gateway → Database

2. triển khai agent trên DB server

Agent giúp:

- phát hiện truy cập trực tiếp

- ghi log truy cập từ console

- phát hiện bypass gateway

Nhờ đó mọi truy cập database đều được giám sát, ghi log và kiểm soát.

## 2.3 DBA có quyền quá lớn

Trong nhiều hệ thống, DBA có quyền rất lớn trên database.

```
SELECT
INSERT
UPDATE
DELETE
DROP
ALTER
GRANT
```

Điều này cho phép DBA 

- truy cập mọi dữ liệu 

- thay đổi cấu trúc database

- xoá dữ liệu

- cấp quyền cho người khác


Ví dụ DBA có thể chạy:

```
SELECT * FROM customers
```

và lấy toàn bộ dữ liệu khách hàng.

→ Điều này tạo ra rủi ro nội bộ rất lớn.

## 2.4 Đáp ứng yêu cầu tiêu chuẩn và audit

Nhiều ngành nghề bắt buộc phải tuân thủ các tiêu chuẩn bảo mật dữ liệu.

Các tiêu chuẩn bảo mật thường yêu cầu:

- theo dõi truy cập database

- audit hoạt động của user

- bảo vệ dữ liệu nhạy cảm

Một tiêu chuẩn phổ biến là PCI DSS. Tiêu chuẩn này áp dụng cho hệ thống xử lý thẻ thanh toán.

Các yêu cầu liên quan database bao gồm:

- Audit database access

- Track user activity

- Monitor privileged accounts

- Protect cardholder data

Ngoài ra còn có các quy định như:

- GDPR – luật bảo vệ dữ liệu cá nhân của châu Âu

- PIPA – luật bảo vệ dữ liệu cá nhân tại Hàn Quốc

Các quy định này yêu cầu kiểm soát truy cập dữ liệu cá nhân, ghi log truy cập dữ liệu, cung cấp audit report.

# 3. Kiến trúc tổng thể của DBSAFER

<img src="D:\Workspace\KT DBSafer\archive\3.DBSAFER-Architecture.jpg">

Trong kiến trúc này:

- DBSAFER Gateway nằm giữa user và database để kiểm soát truy cập.

- Server Agent được cài trực tiếp trên database server để giám sát truy cập ở mức hệ điều hành.

- anagement Server đóng vai trò trung tâm quản lý policy, log và audit.

- Client tools (PC Assist) hỗ trợ người dùng kết nối database thông qua DBSAFER.

Nhờ kiến trúc này, DBSAFER có thể kiểm soát mọi luồng truy cập database.

# 4. Các thành phần chính của DBSAFER

# 4.1 DBSAFER Gateway

Trong kiến trúc tổng thể của DBSAFER, Gateway là điểm kiểm soát truy cập chính. 

Gateway hoạt động như một proxy layer nằm giữa user và database.

Tất cả các kết nối database đều phải đi qua Gateway trước khi tới database server.

Luồng kết nối:

<img src="D:\Workspace\KT DBSafer\archive\4.1.DBSAFER-Gateway-Flow.jpg">

Nhờ đó Gateway có thể kiểm soát toàn bộ truy cập database.

Các chức năng chính của Gateway bao gồm:

- Authentication: Gateway xác thực user trước khi cho phép truy cập database.

- Session Control: Gateway quản lý các session kết nối database.

    Thông tin session bao gồm:

    ```
    User
    Client IP
    Database
    Connection time
    Session ID
    ```

    Admin có thể theo dõi các session này từ hệ thống quản lý.

- SQL Inspection: Gateway phân tích các câu lệnh SQL trước khi gửi tới database.

    Luồng xử lý: User query → DBSAFER Gateway → Policy Engine → Allow / Block → Database

    Ví dụ:

    Query:

    ```
    DROP TABLE customers
    ```
    
    Nếu policy không cho phép:
    
    ```
    query blocked
    ```

- Logging: Gateway ghi log toàn bộ hoạt động database:

    ```
    User
    IP
    SQL Query
    Execution time
    Database
    Client tool
    ```

    Các log này sẽ được gửi về Management Server để lưu trữ và phân tích.

## 4.2 Server Agent

Trong kiến trúc tổng thể của DBSAFER, Gateway kiểm soát truy cập database ở network layer.

Tuy nhiên vẫn tồn tại khả năng user truy cập trực tiếp vào database server và bypass Gateway.

Ví dụ:

```
ssh db-server
mysql -uroot
```

Luồng truy cập này đang là: User → SSH → DB Server → Database không đi qua Gateway.

Để giải quyết vấn đề này, DBSAFER triển khai Server Agent trực tiếp trên database server.

Server Agent hoạt động ở mức host-level monitoring.

Vai trò của Server Agent bao gồm:

- Phát hiện bypass Gateway: Agent có thể phát hiện truy cập database không đi qua Gateway.

- Giám sát console access: Agent theo dõi truy cập database từ SSH session; local terminal; database CLI. Agent sẽ ghi log các query được thực thi

- Bảo vệ database ở mức host: Nhờ Agent, DBSAFER có thể giám sát database ngay cả khi truy cập xảy ra trực tiếp trên DB server. Điều này đảm bảo hệ thống có thể giám sát mọi đường truy cập database.

## 4.3 Management Server

Trong kiến trúc DBSAFER, Management Server là trung tâm quản lý của toàn bộ hệ thống.

Tất cả dữ liệu từ: Gateway, Server Agent đều được gửi về Management Server.

<img src="D:\Workspace\KT DBSafer\archive\4.3.Management-Server-Flow.jpg">

Management Server chịu trách nhiệm:

- Quản lý policy: Admin có thể tạo các rule kiểm soát truy cập database. Các policy này sẽ được áp dụng tại Gateway.

- Lưu trữ log: Tất cả log từ Gateway và Agent được lưu trữ tập trung. Điều này giúp việc phân tích và audit trở nên dễ dàng hơn.

- Cung cấp Dashboard

- Tạo báo cáo audit

## 4.4 PC Assist

PC Assist là client tool được cài trên máy người dùng.

Trong kiến trúc DBSAFER, PC Assist giúp đảm bảo rằng mọi kết nối database từ client đều đi qua DBSAFER Gateway.

Luồng kết nối:

<img src="D:\Workspace\KT DBSafer\archive\4.4.PC-Assist-Flow.jpg">

PC Assist giúp:

- Cấu hình kết nối database.

- Xác thực user.

- Đảm bảo kết nối đi qua Gateway.

Nhờ đó các truy cập database từ developer hoặc analyst sẽ luôn được DBSAFER giám sát.

# 5. Luồng hoạt động của DBSAFER

## 5.1. Sơ đồ

<img src="D:\Workspace\KT DBSafer\archive\5.DBSAFER-Flow.jpg">

## 5.2. Giải thích những hoạt động chính trong sơ đồ

### 5.2.1. Client Connection Phase

Đây là giai đoạn người dùng hoặc application khởi tạo kết nối database.

### 5.2.2. PC Assist – Session Identification Layer

Tất cả các client trên sẽ đi qua PC Assist. PC Assist là DBSAFER Client Tool được cài trên máy người dùng.

PC Assist có vai trò sau:

| Chức năng              | Mô tả                     |
|------------------------|---------------------------|
| Session Identification | Xác định user thật        |
| Client Authentication  | Xác thực user             |
| Secure DB Channel      | Tạo connection an toàn    |
| Enforce Gateway Path   | Ép kết nối đi qua Gateway |

Vấn đề mà PC Assist giải quyết:

Ví dụ: 10 developer dùng chung account DB

```
app_readonly
```

*Nếu không có PC Assist:*

Log DB sẽ chỉ thấy:

```
user = app_readonly
```

Không biết ai thực hiện query.

*Khi có PC Assist*

PC Assist gửi metadata:

```
OS User
Machine Name
IP
Application
DB Account
```

Như vậy DBSAFER có thể trace user thật.

### 5.2.3. User Tracer -  Application Zone

Đối với application server, thường xảy ra vấn đề:

Database chỉ thấy 1 account:

```
app_user
```

Nhưng thực tế có 1000 người dùng truy cập app

DBSAFER sử dụng User Tracer để map identity.

Flow: End User → Application → DB Connection → User Tracer

User Tracer inject user identity vào DB session.

Ví dụ:

```
DB Account: app_user
Application User: ngocduc
```

DBSAFER log:

```
App Account: app_user
Real User: ngocduc
SQL: SELECT balance FROM account
```

### 5.2.4. DBSAFER Security Zone

Đây là trái tim của hệ thống DBSAFER.

Toàn bộ SQL traffic sẽ đi qua `DBSAFER Gateway`

### 5.2.4.1 DBSAFER Gateway Cluster

Trong hệ thống production thường có nhiều gateway để đảm bảo:

- High Availability

- Load Balancing

- Scalability

### 5.2.4.2 DBSAFER Gateway hoạt động như một Database Proxy

Gateway nằm giữa:

Client → Gateway → Database

Gateway chặn toàn bộ SQL traffic

### 5.2.4.3 Gateway Components

Gateway bao gồm nhiều engine:

**Session Manager**

Quản lý session database:

```
User session
DB session
Connection pool
```

Có thể:

- giới hạn số phiên đồng thời
- chấm dứt phiên

**Authentication Engine**

Thực hiện xác thực:

```
User authentication
Device authentication
IP verification
```

Ví dụ: Chỉ cho phép DBA login từ VPN network

**SQL Parser**

SQL Parser phân tích câu SQL.

Ví dụ:

```
SELECT * FROM customers
```

Parser tách ra:

```
Operation: SELECT
Table: customers
Columns: *
```

**SQL Inspection Engine**

Engine này kiểm tra SQL: Có vi phạm policy không?

Ví dụ:

Policy:

```
Không cho phép SELECT * từ bảng customer
```

Nếu user chạy:

```
SELECT * FROM customer

```
Gateway phát hiện:

```
Policy violation
```

**Data Masking Engine**

Nếu query chứa dữ liệu nhạy cảm, DBSAFER có thể:

```
mask dữ liệu
```

Ví dụ:

```
SELECT card_number FROM payments
```

Result trả về:

```
**** **** **** 1234
```

**Audit Logging**

Gateway log toàn bộ:

```
SQL query
user identity
timestamp
source IP
database
result status
```

### 5.2.4.5. Policy Engine – Decision Center

Policy Engine là nơi chứa toàn bộ security rule.

Ví dụ policy:

Developer không được truy cập production DB

Hoặc:

Không cho phép DELETE trên bảng customer
Policy Types

### 5.2.4.6. Policy Decision Flow

Sau khi SQL được phân tích, Policy Engine quyết định:

```
Allow
Block
Mask
Alert
```

### 5.2.4.7. Database Zone

Sau khi query được policy engine cho phép, query mới được gửi tới:

```
Database Server
```

Database có thể là:

- Oracle

- MySQL

- PostgreSQL

- MSSQL

- MariaDB

8. Response Flow

Result từ database sẽ đi ngược lại: Database → DBSAFER Gateway → Client

Trong quá trình này gateway vẫn có thể:

- mask dữ liệu
- log activity