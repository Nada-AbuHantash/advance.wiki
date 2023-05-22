Welcome to the job-listing-project wiki!

job listing is a nodejs/expressjs application that connects to a sql database through mysql server make sure you download and install both nodejs and mysqlserver in your device

project structure
the projects uses a nodejs server whuch connects to SQl databases through my sql server
Table in database :
we create 3 tables in mysql database
1- login=> to sineup and login { name, email , password}.

2- jobs => the information of job 
{Idjob and title ,description,requirements,salary,location,companayname,emailcomapany}.

3 - submission : for cv => {idjob ,idcustmer,cv,coverletter,id}.

 Before beginning the project, you must ensure that the NodeJs Server database configuration is set up correctly. This will allow for easier management and control of the database tables
.
the application provided multiple functionalities through APIs that are :
1- POST: 1-Sineup 2-Login 3-add job  4-addcv  add to database  
Add Job : add new job
Add Cv : add cv to apply job

2 - GET :  1- SEARCH for the CV through the job id, for example job id = 1, displaying all the submitted CV and this job 
2- SEARCH for the JOB through the title or salary or location 
And all JOB :View all posted jobs.
Delete job : delete job through id 
Update job : the update the information in this job
And we have  logout and welcome .
