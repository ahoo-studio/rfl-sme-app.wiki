
### Spec.
- [x] User can update readable status.
- [x] User can remove self out of notification object. (remove self from receivers fields).


### Pass Test by test_scripts...

### Claimer, https://github.com/mzget/rfl-sme-app/wiki/notification-api#claimer

- [x] When user follow your claimed business. **follow (0)**
**TEST** http://git.animation-genius.com:3002/testapi/follow_business

- [x] When user request to be verify employee of your claimed business. **employee_request (4)**
**TEST** http://git.animation-genius.com:3002/testapi/request_employee

- [x] When user request to be sub-claimer of your claimed business. **claim_request (7)**
**TEST** http://git.animation-genius.com:3002/testapi/request_subClaimer

- [x] When user request relationship with your claimed business. **relationship (6)**
**TEST** http://git.animation-genius.com:3002/testapi/business_relationship

- [x] When user post contact-us with your claimed business. **business_contact (11)**
**TEST** 

- [x] when smelink agent approve claim object. **systemMessage (5)**
**TEST** http://git.animation-genius.com:3002/testapi/business_has_claim

- [x] when smelink agent reject claim object. **systemMessage (5)**
**TEST** http://git.animation-genius.com:3002/testapi/business_reject_claim

### User,  https://github.com/mzget/rfl-sme-app/wiki/notification-api#user

- [ ] When bol agent send some message. **systemMessage (5)**
- [ ] When user send chat message.
- [x] When business you followed has claimed.  **claim_approve (8)**
**TEST** http://git.animation-genius.com:3002/testapi/business_has_claim

- [ ] เมื่อ approved sub-claimer. ให้แจ้งเตือน sub-claimer 
**ยังไม่มี spec**
- [ ] เมื่อ verify employee. ให้แจ้งเตือน employee.
**ยังไม่มี spec**

### Link.
- [x] when accepted_link_request. **link_accepted (10)**
- [x] when link_request. **link_request (2)**
**Test** realtime event ได้ที่ (user ที่ใช้ test@test.com)
- http://git.animation-genius.com:3002/testapi/request_link
- http://git.animation-genius.com:3002/testapi/accepted_link

### Realtime.
- [x] เมื่อมี noti-object ไหม่ จะส่ง "NEW-NOTICE" event มาบอก