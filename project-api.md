The language was used php .
The database connection status has been checked.
We have created a database named `job-board`.

function.php
The function file has been created. It includes.
Checking the connection to the server, if it is connected, you can use tables, view data, and perform the required operations such as adding, deleting, and storing….using the URL through postman.

create.php
This page to add jobs to the `job-list` table in the database by using post request.
If the post request on the function page is invoked, the request will be completed, and if the method of adding post is not allowed, the method will not be allowed
The post is completed through the storeJob function, which checks the entered values and makes sure they are empty or not by giving an error.
For the email, if it is empty, it is not a problem. The function adds it to the table. If the email is empty, it puts the id - null. If it is not empty, and the email is entered, it brings the id from the table and adds it.

apply.php
The job submission page that works as an addition to the `job-applications` table is similar to the create page, but with the difference in the location of the function for the `job-applications` table, the functions are located on the application page.
function addApp same function storeJob but it insert new app POST .

deleteJobList.php
This page to delete jobs from the `job-list` table in the database by using delete request, it takes the id for job if ,it not set it give message to enter it , then it deleted.

deleteApp.php
This page to delete app from the `job-applications` table in the database by using delete request, it take Job id and Seeker email, if one of it is empty tell the user to enter it, then we find the id for Seeker then delete the application with this Job id and Seeker id.

updateJobList.php
This page to update jobs at the `job-list` table in the database by using put request, it take the id for job as parameter to update according to it and the job information as input, only employer email can be null , if other input is empty asked the user to enter it, then we find the id for employee and make the update.

updateApp.php
This page to update app at the `job-applications` table in the database by using put request, it take id for application as parameter to update according to it, and cover letter, resume and status as input, must be not empty, if one of them is empty asked the user to enter it, then make the update.

getJob.php
This page to display values of jobs from the `job-list` table in the database by using get request, there are two case, if the user does not enter anything then it return all job, the second case when the user enter key to search according to it , the user can search by salary, location, title of job , and he should enter info which is the value for the key and her email , to store the search in database.

getApp.php
This page to display values of  app from the `job-applications` table in the database by using get request, this page to return all application for spacific job by enter it id.

getemployerApp.php
This page use function getMyApp from page application to get employer App , this page to return all application that the seeker do by enter it email.

We also use external api to show the map.


