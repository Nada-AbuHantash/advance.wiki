### add cv:

need to send cv to specific job push API
`http://localhost:3000/www.linkedin.com/addCv` type post,add to the table in database and print (ADD successfully)send satus 200


### search cv by job id :

`http://localhost:3000/www.linkedin.com/searchcv/1` push API 
type get ,then in back select all cv based on id the job if not found send status 404 else return all cv in list at the client, send status 200 and print the list .


