### Product search

/api/product/:keyword => **POST** (keyword: string) => PDtextResult

```javascript
type PDtextResult = {
    SearchPDTextElastic: {
        keyword: string;
        word_analysis: string;
        synonym: string;
        paging: {
            pageNo: number;
            pageSize: number;
            totalPage: number;
        },
        status: any;
        resultsList: Array<{
            company_id: string;
            pd_text: string;
            business: any;
        }>;
        totalData: number;
    }
}
```