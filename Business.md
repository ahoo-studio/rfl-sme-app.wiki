**getBusinessInfo(business_id: string)**

* http://git.animation-genius.com:3002/api/business/57626b3e60a7d2b32648c8a5

**create(data: any)**

`
fetch(CONFIG.BOL_REST.businessApi + "create",
 {
     method: "POST",
     headers: {
       'Accept': 'application/json',
       'Content-Type': 'application/json',
     },
     body: JSON.stringify(data)
 });;
`

**uploadBusinessLogo**

//@ request multipart. formData.

    let xhr = new XMLHttpRequest();
    xhr.open('POST', CONFIG.BOL_REST.businessLogos + "/uploadBusinessLogo"); 


**getClaimer()**

**getEmployee()**

**getRelationShip()**

**followBusiness()**

**requestRelationShip()**

**rewardAndCert()**

**businessSummary()**

**businessProfile()** //@ ข้อมูลจากกรม

**financialInfo()**

**contactInfo()**

