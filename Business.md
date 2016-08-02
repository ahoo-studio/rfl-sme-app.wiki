**getBusinessInfo(business_id: string)**
TEST Request.
* http://git.animation-genius.com:3002/api/business/57626b3e60a7d2b32648c8a5

**create(data: any)**
TEST.
fetch(CONFIG.BOL_REST.businessApi + "create", {
            method: "POST",
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json',
            },

            body: JSON.stringify(data)
        });;
