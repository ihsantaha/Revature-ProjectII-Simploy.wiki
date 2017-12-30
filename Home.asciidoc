Welcome to the Revature-ProjectII-Simploy wiki!
# What is Simploy?
 Simploy is a one stop website for JobSeekers and Employers. 

Employers who are seeking a well defined skillset for a job will be at ease with Simploy's JobSeeker's easy to search database! JobSeekers will be thrilled at the time saved finding jobs that fit their individual talents! 



any time you see unsupported media type CHANGE your body's send type to application.json  (default is text)
--------------------------------------------------------------------------------------
Users


Add user:
/User/
Post
takes user in format:
{
      "firstName": "asd",
      "lastName": "asd",
      "email": "asd32423",
      "pnumber": "asd",
      "password": "asd",
      "role": 0
  } 
(DONT SEND ID)
returns user sent in with id
(use: registration)


LOGIN: 
POST 
/User/login
 takes user in format:
 {"email":"ui","password":"pls"} 
(only needs proper  email and password) 
returns user if found 
returns blank/(null?) if not 
(use:login)


Update: 
POST
/User/update
takes user in format: 
{"firstName":"asdqwd","lastName":"aqwdsd","email":"dwqwd","pnumber":"333333","password":"pqwdls","role":0,"id":2}
DO NOT SEND BLANKS OR NULLS FOR ANY PART OF THIS, it will store it. NEEDS id
returns user if found 
returns exception if not ( id isn't present) 
(Use:update user)



----------------------------------------------------------------------------------------------------
Resume's

All resume's 
GET
/Resume
returns all resumes AND USER ASSOCIATED  AND SKILLS[]
(use: filling out data tables) 


Add resume's 
POST
/Resumes
Takes resume in format :
    {
        "description": "egfergr23ey",
        "user": {
            "id": 3
        }
    }
user.id in above is the corresponding user's ID to the resume  (ONLY ONE PER USER, server will accept multiple.. don't do it, use get resume by uid beFORE adding a resume to make sure there isn't one associated)
returns the resume object created (will send back blanks for user object but server side it is full) +  skills object array 


Find Resume by User ID 
POST
/Resumes/uid
Takes User in format :
 {
   "id": 3
 }
(can accept a full fledged user as well)
returns the FULL resume with all user object + skills 
returns status 400 if id isn't found 


























------------------------------------------------------------------------------------------
Functions strictly for testing:
(no actual use on website)
/////////resume/////////

Get Resume by ResumeID:
Resume/id
Post
takes in Resume object: 
  {
		"resId": 4
    }
returns the Resume build (user object/skills object array /Resume members) 




///////////Users////////////

get all users: 
/User/
GET
returns all users 


Find user by ID:
POST
/User/id
takes user in format: 
{"id":2}
also accepts a blank user sans id... because that just makes sense. 
returns  user if found
returns blank/ (null?) if not  

