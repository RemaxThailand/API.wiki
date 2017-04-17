สารบัญ
=================

  * [system](#system)

system
======
ข้อมูลหลัก
----
ข้อมูลระบบต่างๆ ที่สามารถเรียกใช้ API ได้

_ตัวอย่างข้อมูล_

` a1:
   { secretKey: 'abc123',
     name: 'System Name',
     description: 'System Description' }`

origin
----
การอนุญาตเข้าสู่ระบบโดยตรวจสอบ Domain ต้นทาง

_ตัวอย่างข้อมูล_

`origin: { 'https://www.allowed-website.com': { id: 'a1' } }`

key
----
การอนุญาตเข้าสู่ระบบโดยตรวจสอบจาก API Key

_ตัวอย่างข้อมูล_

`key: { 'AABBCC': { id: 'a1' } }`