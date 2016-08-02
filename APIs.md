**Dynamic banners for intro page.**

/api/ads : pageType : intro, highlights, login

Request 

- type: number
- device: IOS, IOS6 ,IOS6S ,IOS6PLUS ,IOS6SPLUS ,ANDROID

Response

- title : String limit char.
- content : String.
- media : {url:URL , mimetype: String, auto:Boolean}
- link : { url: Link url , target:String}


**Users**

/users/signup

- email :
- password : 

/users/profile : id

- _id
- first_name
- last_name
- avatar
- mobile
- gender
- birthday
- occupation
- facebookId
- email
- password
- devicesToken: string[];
- registerDate
- linkeds : [ _id ]
- follower : [ _id ]
- sharedBy : [ _id ]
- companies: [ _id ]
- defaultCompany : string (for default card)
- link_requests : [ _id ]
- trash_link_requests : [ _id ]
- link_cards : [ _id ]
- status : [activated, pending, deactivate]

**Search User**

/users/search/: query

** Bussiness **

/api/sugguestbussiness/ : keyword

- companyname
- companyid
- taxid

/api/bussiness : id

- companyname
- companyid
- taxid
- address
- claimed
- avatar
- tel
- industry
- status : active, inactive
- location
- links 
- followers
- posts
- claimers
- trade name
- business name
- registration_no
- registration_date
- capital
- product_description
- website


**Static Page**

/api/contents/terms

/api/contents/policy

