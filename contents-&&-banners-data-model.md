``` javascript
export interface IContent {
    _id: any;
    title: string;
    content: string;
    slug: string;
    status: Boolean;
    image: string;
    ranking: Array<string>;
  online: true;
  effectiveDate: {
      from: Date;
      to: Date;
  };
  order: number;
  createdAt: Date;
  createdBy: string;
  approvedAt: Date;
  approvedBy: string;
  view: number;
  share: number;
};
```

### Sample

```Json
{
    "_id" : ObjectId("579058cf0e015d981e6dddb6"),
    "status" : 1,
    "slug" : "explore",
    "title" : "Top 10",
    "content" : "Retail Over Internet",
    "image" : "http://smelink.animation-genius.com:9000/images/explore/ecommerce.png",
    "ranking" : [ 
        "0105548146181", 
        "0105554059987", 
        "0105557000380", 
        "0105532090059", 
        "0105547146896", 
        "0105552090879", 
        "0105543028996", 
        "0105540094033", 
        "0105548051970", 
        "0115549002689"
    ],
    "online" : true,
    "effectiveDate" : {
        "from" : ISODate("2017-01-01T00:00:00.000Z"),
        "to" : null
    },
    "order" : 3,
    "createdAt" : ISODate("2017-01-26T12:30:47.000Z"),
    "createdBy" : "crism@bol.co.th",
    "status" : 1,
    "approvedAt" : ISODate("2017-01-26T12:31:33.000Z"),
    "approvedBy" : "crism@bol.co.th"
}
```