User API : http://git.animation-genius.com:3002/users

* get() : UserModel[]

* get(id: string): UserModel[]

* router.post('/') :
* 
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