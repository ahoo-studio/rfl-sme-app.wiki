**Collection name is "businesses"**

```javascript
var DBSchema = new mongoose.Schema({
  comp_id: Number,
  reg_id: String,
  reg_date: Date , 
  reg_type: Number ,
  reg_capital: Number , 
  comp_status: Number ,
  state_date: Date ,
  industry_group: Number , 
  industry_estate: String ,
  trade_name: String , 
  tsic: Number , 
  pd_text: String ,
  addresses: {
    address: String ,
    sub_district: Number ,
    district: Number ,
    province: String ,
    country: String ,
    zipcode: Number
  },  
  loc : { 
    coordinates: [Number]
  },
  group_status : {
	  th : String ,
    en : String 
  },
  s_name : {
    th : String ,
    en : String 
  },
  name : {
      th : String ,
      en : String
  },
  telephone:{no:String , extension:String},
  fax:String ,
  email:String,
  url:String ,
  cliam_status : Boolean,
  cliamer : [Number] ,
  logo: String ,
  cover: String,
});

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
    "_id" : ObjectId("57984c3586ac4435408c4c70"),
    "comp_id" : null,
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
        "zipcode" : "10100",
        "no" : "12",
        "moo" : "123",
        "soi" : "12",
        "floor" : "121",
        "road" : null
    },
    "loc" : {
        "coordinates" : [ 
            "loc[coordinates][0]", 
            "loc[coordinates][1]"
        ]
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
        "th" : "RFL",
        "en" : "RFL"
    },
    "telephone" : {
        "no" : null
    },
    "fax" : null,
    "email" : null,
    "url" : null,
    "cliam_status" : null,
    "logo" : "http://smelink.animation-genius.com:3002/uploads/businessLogos/56646190-8d2e-11e6-8723-3724af0e2c60.JPG",
    "last_update" : ISODate("2016-10-14T08:57:00.253Z"),
    "summary" : "Formerly call research for life",
    "social" : {
        "facebook" : "",
        "twitter" : "",
        "youtube" : "",
        "linkedin" : "",
        "google+" : "",
        "instagram" : ""
    }
}
```