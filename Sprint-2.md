## User Stories
As a webuser, I want to be able to view my profile and my resume  
As a webuser, I want to be able to modify my resume and my informations  
As a webuser, I want to be able to see job postings meeting my skills  
As a webuser, I want to be able to search for specific type of jobs or employer  
As a webuser, I want to be able to send my application to the jobs that interest me  

## User backlog

Browsing for available postings  
Creating and Managing Student Profile  

## Task Breakdown
Asmae Loulidi: Implementation of the home page, login page  
Muiz Madadi: Implementation of the job feed, navigation and search bar  
Maxim Bacar: Implementation of the database, and the backend to access user's information and job postings  
Gagan Bhogal: Implementation of the backend, login and database access  

## Test Cases 
Testing requirement: Switching between pages(link to other pages of the website properly works)  
Quick description: The buttons on the navbar should redirect the client to the proper page  
Prerequisite: Front-End of the pages must be completed and the buttons on the navbar must function properly  
Input: none  
Expected output: Redirection to other pages  
Observed output: Buttons redirect to expected pages  
Verdict: Passed  
Comments: Finish other pages to connect them to the navbar  
  
Testing requirement: Login client account  
Quick description: Once the client logs in to his account, if the password he entered is right he should be redirected to his profile page. If not, there is an "invalid" message that appears on the page  
Prerequisite: Database connected, front end of the login + profile page is done  
Input: Username(Email address), matching passwords  
Expected Output: Redirection to expected profile page or invalid message  
Observed output: Redirection to expected profile page or invalid message  
Verdict: Passed  
Comments: Display message in a better way for invalid password  


## Next Sprint
Asmae Loulidi: Create the front end of the profile for the employers and implementation in front end to apply to jobs  
Muiz Madadi: Create the front end of the customization of the profile by employers and enable employers to create job postings  
Maxim Bacar: Create an algorithm to suggest new job postings, and enable the ability to apply to jobs. Implementation of the message system  
Gagan Bhogal: Create the backend to manage the employer's profile and be able to add postings  