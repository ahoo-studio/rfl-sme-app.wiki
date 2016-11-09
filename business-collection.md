**Collection name is "businesses"**

```javascript
export interface BusinessSchema {
  _id: String,
  comp_id: Number | any,
  reg_id: String,
  reg_date: Date,
  reg_type: Number,
  reg_capital: Number,
  comp_status: Number,
  state_date: Date,
  industry_group: Number,
  industry_estate: String,
  trade_name: String,
  tsic: Number,
  pd_text: String,
  addresses: {
    address: String,
    sub_district: Number,
    district: Number,
    province: Number,
    country: String,
    zipcode: Number,
    no: String,
    moo: String,
    soi: String,
    soi_th: String,
    floor: String,
    road: String,
    road_th: String,
    room: String,
    building: String,
    building_th: String,
    mooban: String,
    mooban_th: String
  },
  loc: { type: { type: String }, coordinates: [Number] },
  group_status: {
    th: String,
    en: String
  },
  s_name: {
    th: String,
    en: String
  },
  name: {
    th: String,
    en: String
  },
  organization_type: string,
  telephone: { no: String, extension: String },
  fax: String,
  email: String,
  url: String,
  cliam_status: Boolean,
  cliamer: [Number],
  logo: String,
  cover: String,
  summary: String,
  social: {
    facebook: String,
    twitter: String,
    youtube: String,
    linkedin: String,
    google: String,
    instagram: String
  },
  last_update: Date,
  card_update: Date,
  lastModified: Date
};
```

###Sample1

```json
{
    "_id" : ObjectId("57626b3e60a7d2b32648c8c9"),
    "logo" : null,
    "cliam_status" : false,
    "url" : null,
    "email" : null,
    "fax" : null,
    "industry_estate" : null,
    "pd_text" : "อุตสาหกรรมตั้งโรงเลื่อยจักร",
    "tsic" : 1710175,
    "industry_group" : 2010002,
    "state_date" : null,
    "comp_status" : 1040005,
    "trade_name" : "Trade Name 1001054934",
    "reg_capital" : 1500000,
    "reg_type" : 1010001,
    "reg_date" : ISODate("1952-06-17T17:00:00.000Z"),
    "reg_id" : "RG 1001054934",
    "comp_id" : 1001054934,
    "telephone" : {
        "no" : ""
    },
    "loc" : {
        "coordinates" : [ 
            null, 
            null
        ]
    },
    "addresses" : {
        "zipcode" : 37000,
        "country" : "THAILAND",
        "province" : 1070026,
        "district" : 1060342,
        "sub_district" : 1192752,
        "address" : " Chayangkoon"
    },
    "group_status" : {
        "th" : "ไม่ดำเนินกิจการ",
        "en" : "Inactive"
    },
    "s_name" : {
        "th" : "บริษัทตัวอย่าง 1001054934",
        "en" : "Sample Company 1001054934"
    },
    "name" : {
        "th" : "",
        "en" : "ABB INC"
    },
    "__v" : 1
}
```

###Sample2
```json
{
    "_id" : ObjectId("57979e966362fe864d2c8489"),
    "comp_id" : 123456789,
    "reg_id" : null,
    "reg_date" : null,
    "reg_type" : null,
    "reg_capital" : null,
    "comp_status" : null,
    "state_date" : null,
    "industry_group" : null,
    "industry_estate" : "Select your estate",
    "trade_name" : null,
    "tsic" : null,
    "pd_text" : null,
    "addresses" : {
        "address" : "Software Park Thailand",
        "sub_district" : 1190267,
        "district" : 1060062,
        "province" : 1070003,
        "country" : "Thailand",
        "zipcode" : "10110",
        "no" : "12",
        "moo" : "123",
        "soi" : "12",
        "floor" : "11",
        "road" : null
    },
    "loc" : {
        "coordinates" : {
            "lat" : 13.9042251482924,
            "lng" : 100.529621690511
        }
    },
    "group_status" : {
        "th" : null,
        "en" : null
    },
    "s_name" : {
        "th" : null,
        "en" : null
    },
    "name" : {
        "th" : "Ahoo Studio",
        "en" : "Ahoo Studio"
    },
    "telephone" : {
        "no" : null
    },
    "fax" : null,
    "email" : null,
    "url" : null,
    "cliam_status" : null,
    "logo" : "http://git.animation-genius.com:3002/uploads/businessLogos/4eee0090-6e6d-11e6-9918-a7936923f86e.jpg",
    "summary" : "This business has a lot of professional programmer, everyone is iv 100.",
    "social" : {
        "facebook" : "",
        "twitter" : "",
        "youtube" : "",
        "linkedin" : "",
        "google+" : "",
        "instagram" : ""
    },
    "last_update" : ISODate("2016-09-14T10:45:57.050Z"),
    "card_update" : ISODate("2016-08-30T13:20:15.272Z"),
    "cover" : "http://git.animation-genius.com:3002/uploads/businessCover/87039ea0-6e71-11e6-bb76-f139df3ce01d.png"
}
```