#### Work done by the week end of Sept/19/2014
* Literature review 1--the Background of ITS and Development

#### Work done by the week end of Sept/26/2014
* Literature review 2--Previous studies and methods for measuring students’ performance by the use of ITS

#### Week end by Oct/10/2014
* Create timeline for the project.
* Search the following problems:
  * Where to put the start point in the codes indicating that the software is begun to be used is reasonable;
  * How to know whether users go away for other issues or still learn between two recorded time;
  * Any other aspects that are used by researchers to evaluate user's performance involving a digital learning environment;
  * How to implement the function that codes can be modified by high-level users in a pop-up windows while they play the software;
* Write down any questions come to mind and prepare for the meet with professionals in two weeks

#### Week end by Oct/24/2014
* Literature review 3 and summary-- how to investigate students’ performance.
1.	By inserting login and register function, users’ data will be kept by the index of users’ names.
 * Thus, we need to use one computer in our lab as server and create database in the MYSQL;
2.	Once the user login, it will be regarded as the starting point for data being recorded.
3.	The log file can be recorded by every one\two\five minutes(s), depending on our software(How often there might be an action from the user).
  * This will be adjusted after the additional contents are added to the software.

#### Week end by Oct/31/2014
* Complete building the login page:
    * HTML code for the home page is done;
* Create a database in the MySQL
    * (This database will store the username and password for every visitor to our web site)

#### Week end by Nov/14/2014
* Complete building the float windows for the explanations and codes;
    * Based on the current edition, float windows for explaining the software and the algorithm are inserted.
    * New web pages might be added according to the contents.

#### Week end by Nov/21/2014
* Complete building the function of recording user data


I learnt the general  idea about architectural pattern for implementing user interface, which are Model--Viewer--Controller(MVC). This  concept helps me to organize and design my webpages.
#### Week end by Dec/12/2014
* Designing the model based on SVM?

#### Weed end by Dec/19/2014
* Complete two parts this week--Logging out function and the navigation page after logging in. The navigation page displays five parts--"concept", "Class Diagram", "Sequence Diagram", "Simulation" and "Codes". 
* Learn basic python and css and HTML of front-end from "Codeacademy.com" as complement.

#### Weed end by Dec/26/2014
* Build up the contents in the "Concept" section
* Learn basic Javascript for an interactive webpage from "Codeacademy.com".

#### Weed end by Jan/2/2014
* Replace the default template path for "Log In" and "Log Out" module(the default should be in the folder named "registration") within "template" folder. This can be done by modifying two parts:
    1. In the "url.py", the templates for "login" and "logout" should be specified or the system will search the templates within the "registration" folder under the "templates" folder. The "template_name" is the keyword that should be added and the format is similar to:
     
     ```
     (r'^accounts/login/$', login, {'template_name': 'login.html'}),
     (r'^accounts/logout/$', logout, {'template_name': 'logged_out.html'}),
     ```
    2. In the "settings.py", make sure the searching paths for the application templates are added to the "TEMPLATE_DIRS".  To be more easily maintained, relative paths are used instead of absolute paths. The format is similar to:
    ```
    TEMPLATE_DIRS = (
        os.path.join(BASE_DIR, 'templates'),
        os.path.join(BASE_DIR, 'WebPage/templates'),
    ) 
    ```
* Fix the problem of "login_required". The problem is that the page will be directed to the "log in" page after a new user successfully registers. The correct logic should direct the new user to the navigation page after he registers for the first time. The reason for this is that I failed to authorize the newly registered user in the "register" of "views.py". This is solved by adding "authenticate" function in the "register" view.

* Fix the problem of visible password in "log in" page. In the template "login.html", replace ```<input type="text"> ``` with ```<input type="password">``` will make password invisible.

* Rewrite the model for users. 
#### Weed end by Jan/9/2014
#### Spring term invite students to use the software

#### Weed end by Jan/23/2015
Research the definition of "active" and "inactive" user activity.