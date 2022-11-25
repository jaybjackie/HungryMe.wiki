The application will be implemented in 8 iterations. Each iteration has a duration of 1 week.

# Timeline
|Iteration No. |Iteration Date|Major work & Goal(s)|Milestones|
|:---------:|:---------:|:---------|:---------|
|1|10 Oct - 15 Oct.|1. Self study of using tools|Main user stories written, domain model approved by TA.|
|   |   | - Figma, Django, HTML, CSS, Bootstrap|All docs on project wiki. |
|   |   |2. Design example UX/UI|   |
|2|17 Oct - 22 Oct.|1. Build Homepage|Home page can be visited.|
|   |   |2. Display a list of menus for you.|List of menu shown on homepage.|
|   |   |3. Anyone can search for the menu on navigation bar|Users can search for the menu by navigation bar.|
|3|24 Oct - 29 Oct.|1. Users can login, logout and sign Up.|Users can sign up, login, logout.|
|   |   |2.Add a link to “Login” to the foods index page|   |
|4|31 Oct. - 5 Nov.|1. Login with Google(OAuth)|Suggestion feature works.|
| |   |2. Register with Google(OAuth)|Authenticated users can rate and review the suggestions menu.|
| |    |3. Improve the navigation and page layout.|An authenticated user can rate only once.|
|   |   |4. Externalize configuration data for security and portability.|Rating score visible for everyone.|
|   |   |5. Show the Suggested food||
|   |   | - filtered by ingredients, allergy, user’s rating, calories|   |
|   |   |6. Users can rate the menu and review the suggestions menu.|   |
|   |   |7. Users can’t rating again if he is already voted|   |
|   |   |8. Everyone can see the rating score of each menu.|   |
|5|7 Nov. - 12 Nov.|1. Build Top Rated-Dished|Pages can open from the External content button.|
|   |   |2. Build My Cookbook page|   |
|   |   |3. Build History page|   |
|   |   |4. Community’s Recipe|   |
|   |   |5. Embed pages on the External content button on the navigation bar.|   |
|6|14 Nov - 19 Nov.|1. Deploy web application.|We don’t have to runserver every time we want to use the Web App.|
|   |   |2. Receive feedback to improve Web App.|Get feedback from users.|
|7|21 Nov - 26 Nov.|1. Improve the user's experience.|   |
|   |   |2. Implement the optional features.|   |
|8|28 Nov - 2 Dec.|Must succeed all main Feature and Add documentation.|Add documentation to the GitHub repository.|
|   |   |   |Succeed all main features.|

# Changing in Development Plan

### Current Development Plan PERT Diagram
![Current Dev Plan PERT Diagram](https://lucid.app/publicSegments/view/980f12f6-5ee8-43ba-9976-cc64e5f92591/image.png)

### 1st Version of Development Plan
In the first version of Development Plan, we are focused on the preparation of pages such as Top-Rated Dishes, Community's Recipe, My Cookbook Page and etc. But most of these page is depending on user and rating. So, we have to do put Login, Signup sooner.

Another reasons was we finished the Menu Detail Page later than expected. So, we thinking of adapting the development plan to become much more suitable for the limited of time

> Gantt Chart of the 1st Version of Development Plan
![HungryMe-Sitemap - PERT Diagram](https://user-images.githubusercontent.com/88821578/198293667-2429e3df-8e12-4c5c-9640-c61f5e5d6e13.jpeg)

### 2nd Version of Development Plan.
The former version are not good in placing the order of doing tasks. Then, we put the Login, Signup tasks to have a authenticated user sooner.


> Gantt Chart of the 2nd Version of Development Plan
![HungryMe-Sitemap - PERT Diagram-Edited](https://user-images.githubusercontent.com/88821578/198360645-0c845c40-2573-4dfb-a4fe-1ebb22254511.png)


## Comparison between the Development Plan versions.
![PERT V1](https://user-images.githubusercontent.com/88821578/204015057-3bfcd50e-2ad4-4bd1-a0c0-9d954b19c4db.png)
![PERT V2](https://user-images.githubusercontent.com/88821578/204015287-868bf1a7-cc89-4498-aabf-bd75a4817f47.png)
![PERT V3](https://user-images.githubusercontent.com/88821578/204015395-ca9333ff-95e4-4c8c-832a-9f88304aea99.png)

# Software Process

Iterative and Incremental Development with 1 week iterations.<br>
Iteration plan with goal, milestones, and tasks updated before start of each iteration.<br>
Project board and Issue Tracker are kept up-to-date and show actual status.<br>
Github Flow to manage development using branches.<br>
Unit testing and code review of all code.<br>
Retrospective at the end of each week. A summary of findings is added to each Iteration Plan.<br>

# Technology and Tools

Python - programming language for server-side web application.<br>
Django web framework used for the application.<br>
Python extensions as needed, such as python-decouple to externalize configuration.<br>
Github as source code repository, issue tracking, and automatic testing.<br>
Github Wiki for project documents.<br>
Github Project for backlog, tasks, and work management.<br>
Visual Studio Code IDE for coding.<br>
