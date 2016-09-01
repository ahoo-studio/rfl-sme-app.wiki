h2. สร้าง business relation method POST ----

http://git.animation-genius.com:3002/api/business/relationship/create


h2. ตัวอย่างข้อมูลสร้าง business relation

var body = {
    "business_1_id" : "57979e966362fe864d2c8489",
    "business_2_id" : "57626b3e60a7d2b32648c8a5",
    "business_relation" : "partner",
    "business_swap" : 0 }


h2. ฐานข้อมูล

business_1_id: //by
business_2_id: //to
business_relation: [partner, member, business unit, parent, subsidiary, representative, distributor, dealer]
business_swap: [0, 1]

request_status:[pending, approve, reject]
request_date: date_time


h2. ระดับ Relationship

= partner

< member

< business Unit

 > parent

x subsidiary

x representative

x distributor

x dealer


h2. เรียกดู Relationship ทั้งหมด

http://git.animation-genius.com:3002/api/business/relationship/:id
http://git.animation-genius.com:3002/api/business/relationship/57626b3e60a7d2b32648c8a5


h2. เรียกดู Relationship by relation_type ทั้งหมด

http://git.animation-genius.com:3002/api/business/relationship/:id/:relation
http://git.animation-genius.com:3002/api/business/relationship/57626b3e60a7d2b32648c8a5/parent