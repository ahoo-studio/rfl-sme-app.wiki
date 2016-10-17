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