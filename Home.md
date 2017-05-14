ตารางที่ 1  ตาราง Data Dictionary ของ user
Name : user
Description : ข้อมูลผู้ใช้งาน
ATTRIBUTE	TYPE	KEY	DESCRIPTION
Id	INT(10)	PK	รหัสผู้ใช้งาน
fname	VARCHAR (255) 		ชื่อผู้ใช้งาน
lname	VARCHAR (255)		นามสกุลผู้ใช้งาน
tel	VARCHAR (10)		เบอร์โทรศัพท์ผู้ใช้งาน
balance	DECIMAL		จำนวนเงินสุทธิ

ตารางที่ 2  ตาราง Data Dictionary ของ item
Name : item
Description : ข้อมูลสินค้า
ATTRIBUTE	TYPE	KEY	DESCRIPTION
itemid	INT(10)	PK	รหัสสินค้า
itemname	VARCHAR (255) 		ชื่อสินค้า
Itemprice	DECIMAL		ราคาสินค้า

ตารางที่ 3  ตาราง Data Dictionary ของ order_header
Name : order_header
Description : ข้อมูลการสั่งซื้อสินค้า
ATTRIBUTE	TYPE	KEY	DESCRIPTION
ordernumber	INT(10)	PK	รหัสสินค้า
itemprice	DECIMAL		ราคาสินค้า
ordertype	INT(10)		ประเภท
-	1 : เติม
-	2 : ซื้อ
userid	INT(10)	FK	รหัสผู้ใช้งาน

