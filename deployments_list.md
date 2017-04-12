### Google Analytic account
- [ ] BOL add user จาก RFl เข้า GA-app เพื่อเข้าไป manage (จะส่ง email ให้ครับ)

### Facebook app.
- [ ] RFL ขอ facebook_id ของ user จาก BOL เพื่อเข้ามาจัดการ content ได้

### API financial ตัว master.
- [ ] RFL ขอ API financial  ตัว master.

### Application
 
***

- [x] กราฟฟิค หน้า splash screen ใหม่ https://1drv.ms/f/s!AuYLDM-kyd41rnmhI_TLwUCN2HXf

For iPhone 5 and iPod touch (5th generation):
* 640 x 1136 pixels

For other iPhone and iPod touch devices:
* 640 x 960 pixels
* 320 x 480 pixels (standard resolution)

For iPad portrait:
* 1536 x 2048 pixels
* 768 x 1024 pixels (standard resolution)

For iPad landscape:
* 2048 x 1536 pixels
* 1024 x 768 pixels (standard resolution)

For iPhone 6:
* 750 x 1334 (@2x) for portrait
* 1334 x 750 (@2x) for landscape

For iPhone 6 Plus:
* 1242 x 2208 (@3x) for portrait
* 2208 x 1242 (@3x) for landscape

***

- [x] Intro banner จำนวน 3 ภาพ https://1drv.ms/f/s!AuYLDM-kyd41rnmhI_TLwUCN2HXf
* Ideally an 2208x2208 image with main content in center 1104x1104

***

- [x] ข้อมูล ของ explore จำนวน 4 - 5 หัวข้อ
                [AKe] – ข้อมูลของ list บริษัท  ตามไฟล์แนบ  และจะส่งภาพ banner ตามไปครับ (ขอ resolution ของภาพที่ใช้สำหรับส่วนนี้ด้วยครับ)
    - [x] ได้ข้อมูล explore แล้ว
    - [x] ภาพ Banners 1024 x 450 https://1drv.ms/f/s!AuYLDM-kyd41rnmhI_TLwUCN2HXf

***

- [x] News จำนวน 3 -4 หัวข้อ
                [Ake] – เตรียมข้อมูลอยู่ครับ  ส่งได้เย็นนี้ครับ (ขอ resolution ของภาพที่ใช้สำหรับส่วนนี้ด้วยครับ)
    - [x] ได้ข้อมูลแล้ว  https://1drv.ms/f/s!AuYLDM-kyd41rnmhI_TLwUCN2HXf
    - [x] ภาพข่าว 1024 x 450

***

- [ ] How to  ขอเป็นลิงค์ VDO จาก youtube  3 วีดีโอ
- [x] FAQ อย่างน้อย 3 หัวข้อ
- [x] Help อย่างน้อย 3 หัวข้อ
- [x] About SMELink
- [x] Terms of Service
- [x] Privacy Policy 

**Contact US Topic**
- [x] Facebook Fanpage
                [Ake] – www.facebook.com/MatchLinkAsia

- [ ] Twitter
                [Ake] – ยังไม่มีครับ

- [ ] Google+
                [Ake] – ยังไม่มีครับ

- [ ] LinkedIn
                [Ake] – ยังไม่มีครับ

- [ ] Youtube channel
                [Ake] – ยังไม่มีครับ

- [ ] Instagram
                [Ake] – ยังไม่มีครับ

- [ ] Line
 
**Account สำหรับ upload app**
  - [ ] apple store
  - [x] google play store
  - [x] คำอธิบาย Application สำหรับ upload app

### Migrate old user.
- [ ] in progress...

### Server

- Security
  - [ ] Authentication
  - [ ] Hardening
- log
  - [ ] App
  - [ ] Mongodb
- Backup
 - [ ] DB
 - [ ] File

### Develop
- [x] rest-api
- [x] back-office
- [x] business-page
- [x] smelink.net
- [x] ios
- [x] android  
- [x] chat-db.
- [ ] chat-server
- [x] cache-server
- [ ] push-notification-server

### Production
- rest-api : #22 
    - [x] v1 :3002/api => /api, 3002/users => /users, 3002/ => /static
    - [x] v2 :3004/api => /v2/api , 3004/users => /v2/users, 3004/ => /static
- [x] back-office : v.1.1
- [x] business-page : #22 : 8080 => /web
- [x] smelink-webhc : #22 : 9000 => /
- [x] ios : #24
- [x] android : #22
- [x] chat-db 
    - matchlink
    - Chat
    - Content
- chat-server : 
    - [x] v1 : 3010 => /gate1, 3050-3054 => /chat1-5
    - [x] v2 : 3015 => /v2/gate1, 3020-3024 => /v2/chat1-5
- chat-api
    - [ ] 3003 => /apichat
- [x] cache-server: 6379 => /cache
- [x] push-notification-server : 4040