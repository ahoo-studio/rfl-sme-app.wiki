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
```javascript
    let xhr = new XMLHttpRequest();
    xhr.open('POST', 'http://git.animation-genius.com:3002/api/businessLogos/uploadBusinessLogo');
```
    
**getClaimer()**

**getEmployee()**

**getRelationShip()**

**requestRelationShip()**

**rewardAndCert()**

**businessSummary()**

**businessProfile()** //@ ข้อมูลจากกรม

**financialInfo()**

**contactInfo()**

