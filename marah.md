### add job :

if you need insert job push API
`http://localhost:3000/www.linkedin.com/addjob`type post ,
in backend check if all the data is not empty,then insert all data in database
and print (add job successful).


### search job:

if you need to search job by the title or salary or location push API 
`http://localhost:3000/www.linkedin.com/searchjobs?salary=900`type get,in backend 

### see all job :

if you need to see all job just push API
`http://localhost:3000/www.linkedin.com/jobs`type get,in backend just select all job from table job in database and display
in list at the customer 

### delete job :

if you need delete job after see all jobs push API
type delete , in backend delet job where Based on idthen if it is not found in the Data Base table print (Job not found)and send sataus 404 else delete the job and print (Job deleted successfully) and send status 200


### update job :

if you need to update any informayion to any job push API 
`http://localhost:3000/www.linkedin.com/deletejob/2`type put ,in backend update job based on id if not founded print (job not found)and send status 404 else update job ,print(Job updated successfully) and send satuts 200