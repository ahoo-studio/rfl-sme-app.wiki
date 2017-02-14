### Scenarios.
**Case :**
- User can links each other by card to card. **CLOSE**
- User can accept or reject a link_request. **CLOSE**
- User can unlink a link and it will be live in trash_link. **CLOSE**
- User can unTrash a link from trashList to link_request_list. **Close**
- User can't links to self card. **CLOSE**
- User can group their link by choose a system defined group type. **CLOSE**`

**Special Case :**
- Claimer or Sub-claimer can **set group** to their team link as "Employee" or "Sub-Claimer".


### Link methods.
- [x] QR scan
- [x] near by card.
- [x] link from business page.
- [x] link from request employee.
- [x] link from request sub-claimer. 

### Set Groups.
- When link card successful and contact has **same business**. **Claimer or Sub-Claimer** can set group of contact to...

    **Check**
   - [x] **Reject** when contact is **claimer** of business.

    **Employee** 
      - when contact **not request to be employee** from business page.

        - [x] set to employee first... 
        - [x] then set to sub-claimer...
        - [x] finally set to employee again...

      - when contact **request to be employee** from business page.
        - [x] set to employee.
        - [x] set to sub-claimer.

    **Sub Claimer** 

      - when contact **not request to be sub-claimer** from business page.

        - [x] set to sub-claimer first...
        - [x] then set to employee...
        - [x] finally set to sub-claimer again...

      - when contact **request to be sub-claimer** from business page.
        - [x] set to sub-claimer.
        - [x] set to employee.

- When link card successful and contact has **same business**. **User** can set group of contact to...

    - [x] Customer
    - [x] Supplier
    - [x] partner
    - [x] friend
    - [x] other

- When link card successful and contact come from **other business**. **User** can set group of contact to...

    - [x] Customer
    - [x] Supplier
    - [x] partner
    - [x] friend
    - [x] other