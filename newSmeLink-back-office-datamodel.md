## NewSmeLink backoffice.

###sitemap...
Modules.
  - [Account](https://github.com/mzget/rfl-sme-app/wiki/newSmeLink-back-office-datamodel#account)
  - [Dashboard](https://github.com/mzget/rfl-sme-app/wiki/newSmeLink-back-office-datamodel#dashboard)
  - [Marketing](https://github.com/mzget/rfl-sme-app/wiki/newSmeLink-back-office-datamodel#marketing)
    - explore
    - ads
    - news
    - how-to
    - support
  - customer service
    - user management
    - business management
    - task management
    - logs
  - admin


##Account
![user-schema](https://github.com/mzget/rfl-sme-app/wiki/images/user_schema.jpg)

```json
user : {
role: 
profile: 
privilege:
tasks:
}
```

## Dashboard
  **(registered, not_register)**
- user 
- Channel ที่เข้าใช้งาน 
- platform 
- Browser 
- language
**(registered only)**
- gender
- age
- occupation
- position level
- industry

**Activity**
- login, activate, not activate
- claim, expire claim, unclaim
- Loan request (No. of Request, approve/reject, max request)
- Report (max request)
- links
- follows

**Usage**

- ช่วงเวลาในการเข้าใช้งาน
- ความถี่ในการเข้าใช้งาน
- คำที่ใช้ค้นหามากที่สุด
- บริษัทที่ถูกกดเข้าดูมากที่สุด
- หน้าจอที่ถูกกดเข้าดูมากที่สุด

## Marketing
 - cms
    - Banner
    - Explore
    - News
    - How to
    - Support
    - Template
 - Gallery
 - Contact Us
```javascript
banner : {
    _id: ObjectId(...)
    status: Boolean
    type_id: bannerType //[Introduction, Video]
    link: String
    content: String
    title: String
    createdAt: Date
    updatedAt: Date
    media: {
        auto: Boolean
        mimetype: String
        url: String
    }
}

enum bannerType{
    Introduction = 0, Video = 1
}
adding to banner {
    createdBy: String //maybe userId or just name
    updatedBy: String //maybe userId or just name
    approvedBy: String //maybe userId or just name
    approvedDate: Date
    status: bannerStatus // [reject, verified, pending, expire]
    effectiveDate: {
        from: Date //if null, immediately use
        to: Date //if null, use forever
    }
    online: Boolean //default true, false when expired; when false this banner will not be used however this banner verified and during effective date
}

enum bannerStatus{
    reject = 0, verified = 1, pending = 2, expire = 3, created = 4
}

contents : {
    _id: ObjectId(...)
    status: Boolean
    slug: String //["news", "tutorial", "explore", "faq", "manual"]
    image: String //path to image; slug in ["news", "explore"]
    content: String //WYSIWYG
    title: String 
    createdAt: Date
    updatedAt: Date
    url: String //path to file; slug in ["manual"]
    views: Integer //slug = "tutorial"
    likes: Integer //slug = "tutorial"
    shares: Integer //slug = "tutorial"
    media: {
        auto: Boolean
        mimetype: String
        url: String
    }
}
adding to contents {
    createdBy: String //maybe userId or just name
    updatedBy: String //maybe userId or just name
    approvedBy: String //maybe userId or just name
    approvedDate: Date
    status: bannerStatus // [reject, verified, pending, expire]
    effectiveDate: {
        from: Date //if null, immediately use
        to: Date //if null, use forever
    }
    online: Boolean //default true, false when expired; when false this banner will not be used however this banner verified and during effective date
}
```