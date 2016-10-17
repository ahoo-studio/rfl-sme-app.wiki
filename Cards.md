```javascript
/**
 * Copyright 2016 Ahoo Studio.co.th.
 *
 * businessCardSchema.ts
 * 
 */

import mongodb = require('mongodb');

/**
 * OfficialContactForm
 */
export class OfficialContactForm {
    level: string = "";
    positionTitle: string = "";
    department: string = "";
    officePhone: string = "";
    officePhone_ext: string = "";
    officeFax: string = "";
    officeFax_ext: string = "";
    officeEmail: string = "";
    website: string = "";
    google_map: string = "";
    facebook_site: string = "";
}

export class CardSchema {
    _id: mongodb.ObjectID;
    _user_id: mongodb.ObjectID;
    _business_id: mongodb.ObjectID;
    addresses: Address;
    logo: string;
    title: string;
    viewed: number;
    links: number;
    verified: boolean;
    officialContact: OfficialContactForm;
    officialBusiness: OfficialBusiness;
    customize: CustomizeCard;
}

export class Address {
    zipcode: string;
    country: string;
    province: string;
    district: string;
    sub_district: string;
    address: string;
}

export class OfficialBusiness {
    business_name: string;
    organization_type: string;
    business_id: string;
    no: string;
    moo: string;
    soi: string;
    floor: string;
    village: string;
    building_name: string;
    industrial_estate: string;
    road: string;
    country: string;
    province: string;
    district: string;
    sub_district: string;
    postal_code: string;

    constructor() {
        this.business_name = "";
    }
}

export class CustomizeCard {
    style: string;
    layout: string;
    fontStyle: string;
    fontColor: string;
    backgroundImage: string;
    backgroundColor: string;
    mobile: string;
    qr: string;
    image: string;

    constructor() {
        this.image = "";
    }
}

```
