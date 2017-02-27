### OTP.

- [x] send T-OTP เมื่อ register account สำเร็จ
- send T-OTP เมื่อ user เปลี่ยนเบอร์โทรศัทพ
    - [x] ให้ส่ง message ไปบอกเบอร์เก่าว่าเปลี่ยนเบอร์ 

`${APP_NAME} : Your OTP number has change to ${new_mobile}`

    - [x] ให้ส่ง T-OTP ไปที่เบอร์ไหม่

`RefCode:${refCode} OTP:${token} is your ${APP_NAME} comfirmation code`

**Specs**
- Timeout 5 นาที
- Token 4 digits

### Email.

**Email Template**
- [x] Activated email.
- [x] Forgot Password. **แก้ template**
- [ ] Inform password changed.
- [ ] Loan =>  Request send.
- [ ] Loan => Pre-Screening.
- [ ] Loan => Bank Offer.
