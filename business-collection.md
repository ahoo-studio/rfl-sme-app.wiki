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
  industrial_estate: Number,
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
  telephone: { no: String, extension: String },
  fax: String,
  email: String,
  url: String,
  cliam_status: Boolean,
  cliamer: [Number],
  logo: String,
  organization_type: string,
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
    "_id" : ObjectId("58203523cd9e215bb8782481"),
    "pd_text" : "ประกอบกิจการค้าอุปกรณ์ฮาร์ดแวร์ ซอฟท์แวร์ รวมทั้งพัฒนาระบบซอฟท์แวร์",
    "tsic" : "1710776",
    "industry_group" : "2010001",
    "comp_status" : NumberLong(1040001),
    "trade_name" : "Trade Name 1003304303",
    "reg_capital" : NumberLong(1000000),
    "reg_type" : NumberLong(1010001),
    "reg_date" : ISODate("2014-08-28T17:00:00.000Z"),
    "reg_id" : "0125557019315",
    "comp_id" : NumberLong(1003304303),
    "loc" : {
        "coordinates" : [ 
            13.9042251482924, 
            100.529621690512
        ]
    },
    "addresses" : {
        "address" : "99/29",
        "zipcode" : "11120",
        "country" : "THAILAND",
        "country_th" : "ประเทศไทย",
        "province" : NumberLong(1070003),
        "district" : NumberLong(1060062),
        "sub_district" : NumberLong(1190267),
        "no" : "99/29",
        "floor" : "6",
        "room" : "ยูนิต เอช 2",
        "moo" : "4",
        "road" : "Chaeng Watthana",
        "road_th" : "แจ้งวัฒนะ"
    },
    "group_status" : {
        "th" : "ยังดำเนินกิจการอยู่",
        "en" : "Active"
    },
    "s_name" : {
        "th" : "อาฮู้สตูดิโอ",
        "en" : "AHOOSTUDIO"
    },
    "name" : {
        "th" : "บริษัท อาฮู้ สตูดิโอ จำกัด",
        "en" : "AHOO STUDIO COMPANY LIMITED"
    },
    "lastModified" : ISODate("2016-12-22T05:22:51.039Z"),
    "last_update" : ISODate("2016-12-22T05:22:51.039Z"),
    "summary" : "success6",
    "social" : {
        "facebook" : "www.facebook.ocm",
        "twitter" : "",
        "youtube" : "",
        "linkedin" : "",
        "google+" : "",
        "instagram" : ""
    }
}
```