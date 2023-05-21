`http://localhost:3000/www.linkedin.com` type of get,it's just main page send status 200 and print ('Welcome to the LinkedIn application')

### sign up:
If you want to subscribe to our app, you need to push API
`http://localhost:3000/www.linkedin.com/register` type of post
first in backend encryption password to security increase, and check if all the data is not empty,then check if acount already exsit return massage (The User already exists)to avoid register the same account many time .if not creat new acount and send status 200.assume go to the login page.


### login:
after sign up when you need to log in you should push API
`http://localhost:3000/www.linkedin.com/login` type of post
in backend retrive all data that match with email pushed in API,then check response if null print (User not found)send status 404 ,if not null check password from database match with entered

no:print(Invalid password) and send status 401,

yes:save email and password in session and print(Login successful)send status 200

### logout:
if you need to log out from account any time push API 
`http://localhost:3000/www.linkedin.com/logout` type of get,
To destroy a session and clear its data


### edit profile :
if you need edit your profile push API
`http://localhost:3000/www.linkedin.com/profile` type put,
in backend I pull id  at the same email saved inside the session and in the save it if failed in this step send satus 404 print(User not found)and no any thing change,but if success  the information change matched with id, update session and send satus 200 print(Update profile successfully)

