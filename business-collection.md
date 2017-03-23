**Collection name is "businesses"**

```javascript
export class GroupStatus {
  static TH_ACTIVE = "ยังดำเนินกิจการอยู่";
  static TH_INACTIVE = "ไม่ดำเนินกิจการ";
  static EN_ACTIVE = "Active";
  static EN_INACTIVE = "Inactive";
}

export interface IBusinessSchema {
  _id: String;
  comp_id: number | any;
  reg_id: String;
  reg_date: Date;
  reg_type: number;
  reg_capital: number;
  comp_status: number;
  industry_group: number;
  industrial_estate: number;
  trade_name: String;
  tsic: number;
  pd_text: String;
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
  };
  loc: { type: { type: String }, coordinates: [number] };
  group_status: {
    th: string,
    en: string
  };
  s_name: {
    th: String,
    en: String
  };
  name: {
    th: String,
    en: String
  };
  telephone: { no: String, extension: String };
  fax: String;
  email: String;
  url: String;
  claim_status: Boolean;
  claimer: [number];
  logo: String;
  organization_type: string;
  cover: String;
  summary: String;
  social: {
    facebook: String,
    twitter: String,
    youtube: String,
    linkedin: String,
    google: String,
    instagram: String
  };
  last_update: Date;
  card_update: Date;
  lastModified: Date;
  claimed_date: Date;
  source: string;
};
```