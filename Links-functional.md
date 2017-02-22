### Specs.
- [x] User can links each other by card to card.
- [x] User can accept or reject a new link_request.
- [x] User can unlink a link and it will be live in trash_link. **Block**
- [x] User can unTrash a link from trash_link and put them back to link_request_list. **NEW link**
- [x] User can remove a new link in link_request. **Delete Link**
- [x] User can't link with self card.
  - [x] Same card_id can't link.
  - [x] Difference card_id can't link.
- [x] User can group their link by choose a defined group type.

### Link methods.
- [x] QR scan
- [x] near by card.
- [x] link from business page ผ่านหน้า viewcard.
- [x] link from request employee.
- [x] link from request sub-claimer. 
- [x] link from business page ผ่านหน้า list ของ employess, claimers 
- [ ] link from share card. **(แก้เป็น Share หน้า view_card จากเดิม share หน้า qrcode)**

### Scenarios.
**Case :**
- [x] ถ้ายังไม่ได้รับ link กัน แล้ว ขอ QRCode ต้อง link กันทั้งสองฝั่ง
- [ ] ถ้ายังไม่ได้รับ link กัน ทั้งสองฝั่งต้องขอ link ซ้ำกันไม่ได้
- [ ] เมื่อกด Restore จะนำ user ที่อยู่ใน Trash มาไว้ที่ new ใหม่
- [ ] ถ้า User อยู่ใน new เมื่อกด Reject จะหายไปเลย
- [ ] เมื่อลิ้งค์ด้วย QR จะมี Notification ที่เมนู Link ทันที
- [ ] ขอ link แบบ Near by card หลายๆคน พร้อมๆกัน

**Special Case :**
- Claimer or Sub-claimer can **set group** to their team link as "Employee" or "Sub-Claimer".

**Link Status**
- A ขอ link B 
    - [x] A ดูการ์ด B : Wait for B response.
    - [x] B ดูการ์ด A : Wait for B accept.
    - [x] B accepted link A =>
        - [x] A ดูการ์ด B : Linked.
        - [x] B ดูการ์ด A : Linked.
    - [x] B rejected link A => 
        - [x] A ดูการ์ด B : Unlink.
        - [x] B ดูการ์ด A : Unlink.
- A linked with B
    - B unlink A =>
        - [x] B ดูการ์ด A : Rejected => move A to trash.
        - [x] A ดูการ์ด B : Wait for B response.
    - B restore A => 
        - [x] B ดูการ์ด A : Wait for B accept => move A to link_request.
        - [x] A ดูการ์ด B : Wait for B response.

Actions | Linked | New Link | Trash | Waiting | 
------------ | ------------- | ---------- | ---------- | ---------- |
Show card detail | :heavy_check_mark: | | :heavy_check_mark: |
chat | :heavy_check_mark: | | :heavy_check_mark: 
tel | :heavy_check_mark: | | :heavy_check_mark: |

### Set Groups.
1. When link card successful and contact has **same business**. 

    1.1 **Claimer or Sub-Claimer** can set group of contact to...

    **Check**
   - [x] **Reject** when contact is **claimer** of business.

    **Employee** 
      - when contact **not request to be employee** from business page.

        - [x] set to employee first... 
        - [x] then set to sub-claimer...
        - [x] finally set to employee again...

      - when contact **request to be employee** from business page.
        - [x] set to employee.
        - [x] set to sub-claimer.

    **Sub Claimer** 

      - when contact **not request to be sub-claimer** from business page.

        - [x] set to sub-claimer first...
        - [x] then set to employee...
        - [x] finally set to sub-claimer again...

      - when contact **request to be sub-claimer** from business page.
        - [x] set to sub-claimer.
        - [x] set to employee.

    1.2 **User** can set group of contact to...

    - [x] Customer
    - [x] Supplier
    - [x] partner
    - [x] friend
    - [x] other

2. When link card successful and contact come from **other business**.

    2.1 **User** can set group of contact to...

    - [x] Customer
    - [x] Supplier
    - [x] partner
    - [x] friend
    - [x] other