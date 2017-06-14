**Collection name is "businesses"**

```javascript
export class GroupStatus {
  static TH_ACTIVE = "ยังดำเนินกิจการอยู่";
  static TH_INACTIVE = "ไม่ดำเนินกิจการ";
  static EN_ACTIVE = "Active";
  static EN_INACTIVE = "Inactive";
}
```

```javascript
export interface IBusinessSchema {
  _id: any;
  comp_id: number;
  reg_id: string;
  reg_date: Date;
  reg_type: number;
  reg_capital: number;
  comp_status: number;
  industry_group: string;
  industry_estate: string;
  industrial_estate: number;
  trade_name: string;
  tsic: string;
  pd_text: string;
  signatory: string;
  business_size: number;
  loc: { type: { type: string }, coordinates: [number] };
  group_status: { th: string, en: string };
  s_name: { th: string, en: string };
  name: { th: string, en: string };
  telephone: { no: string, extension: string };
  fax: string;
  email: string;
  url: string;
  claim_status: boolean;
  cliamer: [number];
  logo: string;
  organization_type: string;
  cover: string;
  summary: string;
  last_update: Date;
  card_update: Date;
  lastModified: Date;
  claimed_date: Date;
  source: string;
  addresses: {
    address: string,
    sub_district: number,
    district: number,
    province: number,
    country: string,
    zipcode: number,
    no: string,
    moo: string,
    soi: string,
    soi_th: string,
    floor: string,
    road: string,
    road_th: string,
    room: string,
    building: string,
    building_th: string,
    mooban: string,
    mooban_th: string
  };
  social: {
    facebook: string,
    twitter: string,
    youtube: string,
    linkedin: string,
    google: string,
    instagram: string
  };
};
```

```javascript
export interface IDirector {
  _id: any;
  COMPANY_ID: number;
  FULL_NAME_EN: string;
  FULL_NAME_TH: string;
  DATA_ASOF: string;
}
```