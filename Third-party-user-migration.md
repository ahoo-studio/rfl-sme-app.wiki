### Third party user migration.

* [x] copy migrate user info.
* [x] validate user email.
* [x] insert to matchlink user.
* [x] migrated logs. <migrate_result>
* [x] send invite email or welcome email.
* [x] auto create business card.

### Third party migration **Include corpus + smelink**.
- [ ] เมื่อ migrate สำเร็จ ส่งเมล์ Invite ให้ user ตาม user-source พร้อม secret user_id
- [x] user กด activate account จาก email ระบบจะเปิดหน้า create-new-password
- [x] ถ้า user activate account สำเร็จ ระบบ จะส่ง email welcome ให้
### TEST
- [ ] send invite email
- [ ] เปิดหน้า create-new-password จาก email
- [x] send welcome email

**Endpoints**
* => :8088/user <MigrateUser>
* => :8088/user/generateCard <GenerateCard>
* => :8088/user/sendMail <SendEmailToMigrateUser>

```javascript
/** Master migrate data */
export interface MigrateUser {
    _id: any;
    UserName: string;
    first_name_Th: string;
    last_name_th: string;
    Office_Tel: string;
    Office_Fax: string;
    Email: string;
    mobile: string;
    Position: string;
    Rgno: string;
    Company_NameTh: string;
    Company_NameEn: string;
    User_Status: string; // WTF คืออะไรว่ะ
    User_Type: string;
    source: string;
    CreateDate: Date;
    Date_asOf: Date;
    /** Modify fields */
    migrated_date: Date;
    migrate_result: string; // MigrateUserResult
    migrate_reason: string;
    createCard_result: string; // CreateCardResult
    createCard_reason: string;
}

export enum MigrateUserResult {
    rejected = 0, passed = 1
}
export enum CreateCardResult {
    fail = 0, success = 1
}
```