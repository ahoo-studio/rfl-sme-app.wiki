### Authentication.

### Third party user migration.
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
}
```
- [ ] copy migrate user info.
- [ ] validate user email.
- [ ] insert to matchlink user.
- [ ] send invite email to migrated user.
