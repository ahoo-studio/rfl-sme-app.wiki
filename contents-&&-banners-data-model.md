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