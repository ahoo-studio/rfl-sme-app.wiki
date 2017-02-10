### Model
https://github.com/mzget/rfl-sme-app/wiki/contents-&&-banners-data-model

### Get content

**/api/content/:slug => GET** (slug: string) 

### Get explore data

**/api/content/explore/:id => GET** (id: string) 

### Get news data

**/api/content/news/:id => GET** (id: string) 

### View && Share counter

**/api/content/counter => POST** (content_id: string, view?: bool, share?: bool) 