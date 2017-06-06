## Model
https://github.com/mzget/rfl-sme-app/wiki/logs-model

### log session when.
- authen success...
- when user offline or logout.

### POST Log recent_search
**/api/log/recentSearch => POST** (business_id: string, keyword : string, search_type: number, token?: string, user_id?: string) : Log[];

http://smelink.animation-genius.com:3002/api/log/recentSearch

### GET Log recent_search

**/api/log/recentSearch => GET** (token: string | user_id : string) : Business[];

http://smelink.animation-genius.com:3002/api/log/recentSearch

### GET recent_search with search type.

**/api/log/v1/recentSearch => GET** (token: string | user_id : string, search_type: number) : Business[];
