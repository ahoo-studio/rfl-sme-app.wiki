User API : http://git.animation-genius.com:3002/users

* get() : UserModel[]

* get(id: string): UserModel[]

    http://git.animation-genius.com:3002/users?id=57a187bdbe03185a0625d4d1

* get(email: string): UserModel[]

    http://git.animation-genius.com:3002/users?email=test@test.com

* router.post('/signin') : (email, password) : Authentication user.
* 
* router.post('/signup') : (email, password) : Register user.
* 
* router.post('/resetPassword') : (email) : Reset password.
* 
* router.post('/updateProfile') :
*
* router.post('/uploadPicture') :
*
* router.get('/search') :

* router.get('/links/':?email) : to get all links informations.

* router.post('/updateMobileNumber') : req.body = { email, mobileNumber }

**/users/getDefaultCard => GET** (userId: string) : User[].defaultCardId

http://git.animation-genius.com:3002/users/getDefaultCard?userId=57a187bdbe03185a0625d4d1

**/users/setDefaultCard => POST** (userId: string, cardId: string) : UpdateResultOps

http://git.animation-genius.com:3002/users/setDefaultCard

### Online Status

**/users/online_status => POST** (online_status: boolean) : { Success: boolean }

http://git.animation-genius.com:3002/users/online_status

**/users/online_status => GET** (id: string) : { Success: boolean, result : User }

http://git.animation-genius.com:3002/users/online_status?id=58295774eeba393ac8c0bc66

### Send Activate Email

**/users/send_activate_email => POST** (user_id: string) : { success, message, result }

http://git.animation-genius.com:3002/users/send_activate_email

### Activate Email

**/users/activate_email => POST** (user_id: string) : { success, message, result }

http://git.animation-genius.com:3002/users/activate_email