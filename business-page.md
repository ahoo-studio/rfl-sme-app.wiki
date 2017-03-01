# Calling API
## CASE user not login && business not claim
- [x] 1. business info (api/business/)
- [x] 2. follower (api/business/businessFollow/getBusinessFollowsCount)
- [x] 3. view (api/business/getViews/)
- [x] 4. reward (api/business/reward/)

note load - 8

## CASE user not login && business claim
- [x] 1. business info (api/business/)
- [x] 2. follower (api/business/businessFollow/getBusinessFollowsCount)
- [x] 3. view (api/business/getViews/)
- [x] 4. reward (api/business/reward/)
- [x] 5. claimer (api/business/claim/getVerifyClaimerByBusinessId)

note load - 7

## CASE user login && business not claim
- [x] 1. business info (api/business/)
- [x] 2. follower (api/business/businessFollow/getBusinessFollowsCount)
- [x] 3. view (api/business/getViews/)
- [x] 4. reward (api/business/reward/)
- [x] 6. user info (users?id=)
- [x] 7. user follow status (api/business/businessFollow/followBusiness)
- [x] 8. financial (api/financial/info)
- [x] 9. director (api/business/director/)

note load - 6

## CASE user login && business claimed
- [x] 1. business info (api/business/)
- [x] 2. follower (api/business/businessFollow/getBusinessFollowsCount)
- [x] 3. view (api/business/getViews/)
- [x] 4. reward (api/business/reward/)
- [x] 5. claimer (api/business/claim/getVerifyClaimerByBusinessId)
- [x] 6. user info (users?id=)
- [x] 7. user follow status (api/business/businessFollow/followBusiness)
- [x] 8. financial (api/financial/info)
- [x] 9. director (api/business/director/)
- [x] 10. this business verify claim(by me)(api/business/claim/getVerifyClaim)
- [x] 11. all my claim (api/business/claim/getMyClaimedBusiness)
- [x] 12. card (api/card/user/)
- [x] 13. employee (api/business/businessEmployee/allEmployeeInfo)
- [x] 14. relation (api/business/relationship/)

note load - 0


# Test case
## Upload Logo
- [ ] don't have logo -> display first char -> upload logo success -> display new logo
- [ ] have fail logo -> display first char -> upload logo success  -> display new logo
- [ ] have logo -> display logo -> upload logo success  -> display new logo

## views
- [x] display with prefix ex. 999 -> 999, 4500 -> 5k

## follower
- [ ] followers < 2 display "Follower" else display "Followers"
- [ ] followers > 999 display "999+"

## request subclaimer
- [ ] can request one time

# Data
tab name ["home","profile","director","relation","contact"]