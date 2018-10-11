<!DOCTYPE html>
<html lang="en">

<head>
<link rel="stylesheet" type="text/css" href="https://drive.google.com/file/d/1esLPXnCiuOOm82G95Y4t0tci_B7NFmpq/view?usp=sharing">
<h1>ScrumBag</h1>
</head><br/><br/>

<b><h2>Navigation</b></h2><br/>
<ol type="1">
<li><a href="#Introduction">Introduction</a></li>
<li><a href="#Description"> Description </a></li>
<li><a href="#Scope"> Scope </a></li>
<li><a href="#Overview"> Overview </a></li>
<li><a href="#Languages"> Languages </a></li>
<li><a href="#Schedule"> Schedule </a></li>
<li><a href="#Feature backlog"> Feature backlog </a></li>
   
  <ol>
  <li><a href="#User Interface">User Interface</a></li>
  <li><a href="#Permissions">Permissions</a></li>
  <li><a href="#Burndown">BurnDown</a></li>
  <li><a href="#Database">Database</a></li>
   </ol>
<li><a href="#Functional Requirements">Functional Requirements</a></li>
<li><a href="#Diagrams">Diagrams</a></li>
</ol>
<br/>
<br/>
<br/>
<br/>
<br/>

<ol type="1">
<a id="Introduction"><h2><b><li>Introduction</li></b><br/></h2></a>
     
<h3>Purpose</h3>
<br>
             ScrumBag is a web-based application that allows teams to work together using the Scrum Management Technique 
             in a real-time environment. The objective of this application is to simplify the Scrum Management process by 
             incorporating unique user logins, drag-and-drop task cards, and the ability to view, but not modify, other 
             teams' current progress. This wiki will further detail how the application will be implemented and the 
             features that will be included. 
<br>
<h3>Scope</h3>
<br>
             The Scrum Management System is a model of the agile method that uses incremental development methods to break 
             smaller-scale projects into individual tasks that are assigned to users. As this is for project management 
             and therefore teams, the intended user is a company with smaller teams.
             <br>
             The company administrator will initialize all of the employees and indicate what teams that are applicable to 
             the individual employee. Each employee registers with the program and the database connects that unique 
             employee with their tasks, projects, and teams. 
<br>
          <h3>Overview</h3>
<br>
             The following sections will break down the aspects of the Scrum method and how this web application will 
             implement the method. 
     


<br>

<a id="Description"><h2><b><li>Description</li></b></h2></a>
<div>
<h3>Scrum Terminology</h3><br>
Scrum management has a flexible hierarchy that consists of Dreams, Novels, Epics, Stories, and Tasks using sprints.
<br>
      <div>
        <ul>
          <li><b>Sprints:</b></li>
			A time measurement (can be 2-3 weeks) where certain tasks are scheduled to be worked on. At the 
                        end of the sprint the team's project is reviewed for progress.
          <li><b>Dreams:</b></li> 
			The ultimate goal that you want to achieve but it is not well defined.
          <li><b>Novels:</b></li>
			A large project that is broken into multiple epics(chapters). Novels have a bit more direction 
                         than Dreams but they are still abstract.
          <li><b>Epics:</b></li>
			A large scale project that can be broken down further into stories. Epics begin the process of 
                        defining a basic outline and overall goal. 
          <li><b>Stories:</b></li>
			Also known as projects. Stories have main goal to achieve and when put together they fulfill their 
                        Epic parent. 
          <li><b>Tasks:</b></li>
			Small, assigned items that are organized into columns which identify the progress that they have 
                        made. Each task is assigned a point value which coordinates with how long the task should take to 
                        complete.
          <li><b>Project Board:</b></li>
			Each project will have a virtual board that includes columns where the tasks are placed. The 
                        columns available to users will be: Sprint Backlog, Doing, Done, and Information Locked.
                       <div>
                        <ul>
			    <li>Sprint Backlog:</li>
				The tasks that need to be completed in the current sprint. 
			   <li>Doing:</li>
				Tasks that have been assigned to a team/person that is in progress.
			   <li>Done:</li>
				Completed task.
			   <li>Information Locked:</li>
				When a task cannot be completed for some reason, the task is locked until the issue can be 
                                solved. 
                       </ul>
         </ul>
      </div>


<h3>Scrum Hierarchy</h3>
<img src="https://vectr.com/mnutter5/e10Axd5Z13.svg?width=640&height=640&select=eZNJFpyJL">
<h3>Scrum Users</h3>
   <div>  
       <ul>
           <li>Administrator</li>
                 Able to enter employee information, assign and create projects/tasks.
           <li>Manager</li>
                 Able to view and modify all projects of the teams they manage.
           <li>Employee</li>
                 Able to view all projects. Only able to modify projects where they are on the team.
       </ul>
    </div>
</div>

<a id="Requirements"><h2><b><li>Requirements</li></b></h2></a>
<div>
    <ul>
       <li><h3> Requirements</h3></li>
           <p>
              
</div>
ScrumBag is marketed to companies who want to organize their teams to better achieve their goals. The site will allow multiple companies be able to create logins to utilize their own section of the website to track individual departments and those departments' projects. 
<br>
<br>
Each board will be individualized to the team that it was assigned to and will include a burn down chart to keep track of the project and ensure that all of the goals of that particular project will be met.



<a id="Overview"><h3><b><li>Overview</li></b></h3></a>

<div>
<ul>
<li>Login Page</li>
<ul>
<li>Create Login</li>
<li>Sign In</li>
</ul>
</ul>



<ul>
<li>Home Page</li>
<ul>
<li>Link - Home</li>
<li>Link - Department/Team</li>
<li>Link - Board</li>
<li>Link - Settings</li>
</ul>
</ul>

<ul>
<li>Department/Team Page</li>
<ul>
<li>Create/Remove boards</li>
<li>Add/Remove Users</li>
<li>Add/remove Departments/Teams</li>
</ul>
</ul>


<ul>
<li>Board Page</li>
<ul>
<li>Add/Remove Cards</li>
<li>Add/Remove Columns</li>
<li>Add/Remove Users</li>
</ul>
</ul>

<ul>
<li>Settings Page</li>
<ul>
<li>Account Settings</li>
<li>Users</li>
<li>Preferences</li>
<li>Teams</li>
</ul>
</ul>
</div>


<br/>


<a id="Languages"><h3><b><li>Languages</li></h3></b></a>
<div>
<ol type="1">
<li>HTML5</li>
<li>CSS</li>
<li>Python</li>
<li>JavaScript</li>
<li>MySQL</li>
</ol>
<br>

<ul>
<b><li>Front-End</li></b>
<ul>
<li>HTML5</li>
<li>CSS</li>
<li>JavaScript</li>
<li>Python</li>
</ul>
</ul>

<ul>
<b><li>Back-End</li></b>
<ul>
<li>JavaScript</li>
<li>Python</li>
<li>MySQL</li>
<li>Node.Js</li>
</ul>
</ul>


</div>

<h3><a id="Schedule"><li></a>
<b>SCRUM Schedule</b></h3>
<div>
<table>
<table>
    <b>SCRUM Schedule</b>
    <thead>
        <tr>
            <td>Week:</td>
            <td>Topic:</td>
            <td>Completed:</td>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Week 1 9/17</td>
            <td><a href="#User Interface"><b>User Interface</b></a></td>
            <td></td>
        </tr>
        <tr>
            <td>Week 2 9/24</td>
            <td><a href="#User Interface"><b>User interface</b></a></td>
            <td></td>
        </tr>
        <tr>
            <td>Week 3 10/1</td>
            <td><a href="#User Interface"><b>User Interface</b></a></td>
            <td></td>
        </tr>
        <tr>
            <td>Week 4 10/8</td>
            <td><a href="#Permissions"><b>Permissions/ User Group</b></a></td>
            <td></td>
        </tr>
        <tr>
            <td>Week 5 10/15</td>
            <td><a href="#Permissions"><b>Permissions/ User Group</b></a></td>
            <td></td>
        </tr>
        <tr>
            <td>Week 6 10/22</td>
            <td><a href="#Permissions"><b>Permissions/ User Group</b></a></td>
            <td></td>
        </tr>
        <tr>
            <td>Week 7  10/29</td>
            <td><a href="#Database"><b>Database</b></a></td>
            <td></td>
        </tr>
        <tr>
            <td>Week 8  11/5</td>
            <td><a href="#Database"><b>Database</b></a></td>
            <td></td>
        </tr>
        <tr>
            <td>Week 9  11/12</td>
            <td><a href="#Database"><b>Database</b></a></td>
            <td></td>
        </tr>
        <tr>
            <td>Week 10  11/19</td>
            <td><a href="#Burndown"><b>Burn Down Chart</b></a></td>
            <td></td>
        </tr>
         <tr>
            <td>Week 11  11/26</td>
            <td><a href="#Burndown"><b>Burn Down Chart</b></a></td>
            <td></td>
        </tr>
    </tbody>
</table>
</div>
<br/>

<a id="Feature backlog"><h3><b><li>Feature backlog</li></b></h3></a>

<a id="Permissions"><u><b>Permissions / User Groups</b></u><br/></a>
<ul>
<li>1.	The system shall have the ability for a user to create permissions for Users / Groups:</li>
  <ul>
  <li>a. Administrator – Full Control</li>
    <ul>
    <li>i. Ability to Create Users</li>
    <li>ii.  Ability to Modify Users (delete)</li>
    <li>iii. Ability to Create Groups</li>
    <li>iv.  Ability to Modify Groups</li>
    <li>v.  Ability to Assign Permissions to Users / Groups</li>
    <li>vi.  Ability to Modify Permissions to Users / Groups</li>
    <li>vii.  Include “All User – Edit” Permissions</li>
    </ul>
  <li>b.  User – Edit</li>
    <ul>
    <li>i.  Ability to Create Projects, Stories, Tasks List</li>
    <li>ii.  Ability to Modify & Manage Projects, Stories, Tasks List</li>
      <ul>
      <li>1.  Delete Projects, Delete Stories, Delete Tasks from Tasks List. </li>
      <li>2.  Add and Remove Points from Projects, Stories, Task List</li>
      </ul>
    <li>c.  Guest – Read Only</li>
      <ul>
      <li>i.  Ability to View all Projects, Stories, Tasks List but no access to modify.</li>
      </ul>
    </ul>
  </ul>  
  <li>2.  The system shall have the ability to Date & Time Stamp with User Name whenever any user modifications (create, delete, permissions, etc.) are made.</li>
    <ul>
    <li>a.  This is to include:</li>
      <ul>
      <li>i.  User Creation</li>
      <li>ii. User Assignment to Groups</li>
      <li>iii.  Group Creation</li>
      <li>iv.  Group Modifications</li>
      <li>v.  Project Creation</li>
      <li>vi.  Project Modifications</li>
      <li>vii.  Story Creation</li>
      <li>viii.  Story Modification</li>
        <ul>
        <li>1.  Add new stories</li>
        <li>2.  Delete stories</li>
        <li>3.  Update points for Story</li>
        </ul>
    <li>ix.  Task List Creation</li>
    <li>x.  Task List Modification</li>
      <ul>
      <li>1.  Add new tasks</li>
      <li>2.  Delete tasks</li>
      <li>3.  Update points for Tasks</li>
      </ul> 
    <li>xi.  Point Assignment</li>
    <li>xii.  Point Modification</li>
    </ul>
</ul>
<li>3.  The system shall have the ability for an Administrator to assign a user to a Project, Story, Task List.</li>
<li>4.	The system shall have the ability allow the Administrator to manage usernames and passwords.</li>
  <ul>
  <li>a.  Reset Passwords</li>
  <li>b.  Assign Passwords</li>
  <li>c.  Modify User Accounts User Interface (refer to Image below for reference)</li>
  </ul>
<br>
<a id="User Interface"><u><b>User Interface</b></u></a>
<br>
<br>
<li>5.	The system shall have the ability for display a splash screen upon opening the application.</li>
<li>6.	The system shall prompt the user to enter a user name and password.</li>
<li>7.	The system shall validate the username and password for accuracy.</li>
  <ul>
  <li>a.  In inaccurate after 5 login attempts, the system shall disable future login attempts until the administrator resets the password.</li>
  <li>b.  The system shall have the ability send a notification to the administrator to reset the password.</li>
  </ul>
<li>8.	The system shall have the ability for the user to create a Project / multiple Projects.</li>
<li>9.	The system shall have the ability for the user to designate Total Points for the Project.</li>
<li>10.	The system shall have the ability for the user to create a Story / multiple Stories.</li>
<li>11.	The system shall have the ability for the user to designate Total Points for the Story.</li>
<li>12.	The system shall have the ability for the user to create a Task List.</li>
<li>13.	The system shall have the ability for the user to designate points per each Task in the Task List.</li>
<li>14.	The system shall have the ability to sum the points for the Task List and update the Story / Stories and Project / Projects.</li>
<li>15.	The system shall have the ability to sum the points for the Task List and validate against the Story / Stories and Project / Projects for accuracy (make certain points match from bottom to top).</li>
<li>16.	The system shall have the ability for a user to update the points per task and aggregate the total points for the said Story and Project.</li>
<li>17.	The system will be designed to incorporate the following into the Tasks List (table with the following column headers / field names):</li>
  <ul>
  <li>a.  Sprint</li>
  <li>b.  Employee</li>
  <li>c.  Story</li>
  <li>d.  Task Name</li>
  <li>e.  Date Assigned</li>
  <li>f.  Date Completed</li>
  <li>g.  Days to Complete</li>
  <li>h.  Points Assigned</li>
  <li>i.  Points Completed</li>
  </ul>
<li>18.	The system shall have the ability for a user to sort the UI Table (ascending and/or descending) based on the headers / field names on BR # 13.</li>
<li>19.	The Scrum Dashboard will have at minimum 8 separate quadrants.</li>
  <ul>
  <li>a.  These quadrants will house Projects, Stories, Tasks List.</li>
  </ul>
<li>20.  The Scrum Dashboard will have the ability for an Administrator to add quadrants.</li>
<li>21.  The Scrum Dashboard will have the ability for an Administrator to remove quadrants.</li>
<li>22.  The Scrum Dashboard will have the ability for an Administrator to name each quadrant.</li>
  <ul>
  <li>a.  Default Names:</li>
    <ul>
    <li>i.  Dreams</li>
    <li>ii.  Novels</li>
    <li>iii.  Epics</li>
    <li>iv.  Stories</li>
    <li>v.  Sprint Backlog</li>
    <li>vi.  Doing</li>
    <li>vii.  Done</li>
    <li>viii.  Information Locked</li>
    </ul>
</ul>
<li>23.	The Scrum Dashboard will have a search feature / widget to query and obtain specific data:</li>
  <ul>
  <li>a.  User Name with all corresponding Projects, Stories, Tasks List, and aggregate of all points.</li>
  <li>b.  Date with all corresponding Projects, Stories, Tasks List, and aggregate of all points.</li>
    <ul>
    <li>i.  From Field and To Field</li>
    </ul>
      <ul>
        <ul>
        </ul>
      <li>1.  Widget (Calendar)</li>
      <li>2.  Free Form Field with acceptable Date Formats.</li>
    </ul> 
      <li>c.  Projects with aggregate of all Stories, Task Lists and all points.</li>
      <li>d.  Stories with aggregate of all Projects, Task Lists and all points.</li>
      <li>e.  Task List with aggregate of all Projects, Stories, and all points. </li> 
    </ul>
<li>24.  The system shall have the ability for a user to Drag & Drop Projects, Stories, Tasks Lists, etc. through all the quadrants.</li>
<ul>
<li>a.  The system shall automatically Date & Timestamp with the user’s name whenever a Drag & Drop transaction has occurred.</li></ul>
<li>25.  The system shall have the appropriate format in place to allow access from various mediums.</li>   
  <ul>
    <li>a.  This is to include:</li> 
    <ul>
    <li>i.  Tablet</li>
    <li>ii.  PC</li>
    <li>iii.  Mobile Phone (iOS and Android)</li></ul>
    </ul>
<li>26.	The system will have the ability to prompt for confirmation whenever a change is made:</li>
  <ul><li>a.	Modification of any Projects, Stories, Tasks List, Point Movements, etc.</li></ul>
<li>27.	The system will complete the transaction once the prompt has been approved.</li>
<li>28.	The system will have the ability to export the table and the query results into Excel, PDF, JPEG, PowerPoint, etc.</li><br/>

<a id="Burndown"><b><u>Burn Down Chart (refer to Image below for reference)</b></u></a>
<br>
<li>29.	The system shall have the ability to create a burn down chart for multiple Projects.</li>
<li>30.	The system shall have the ability to create a burn down chart for each Project.</li>
<li>31.	The system shall have the ability to consolidate multiple Projects into one Burn Down Chart.</li>
<li>32.	The Burndown Chart will be formatted as a combination chart:</li>
<ul>
<li>a.	Columns and Line Graph.</li>
</ul>
<li>33.	The Burndown Chart will consist of Points Completed Per Day formatted in a Column Chart on the X axis.</li>
<li>34.	The Burndown Chart will display the Days of the Project on the X axis.</li>
<li>35.	The Burndown Chart will display the Total Points on the Y axis.</li>
<li>36.	The Burndown Chart will display the Points Completed on the Y axis.</li>
<li>37.	The Burndown will have the ability to subtract the “Actual Points” from the “Remaining Actual Points” and illustrate this as a line graph burning down.</li>
<li>38.	The Burndown will have the ability to subtract the “Planned Points” from the “Remaining Planned Points” and illustrate as a line graph burning down.</li>
<li>39.	The Burndown Chart will be able to forecast the completion of Actual Points via a line graph to a specific date. </li>
<li>40.	The Burndown Chart will be able to forecast the completion of Planned Points via a line graph to a specific date. </li>
<li>41.	The system shall be able to aggregate all Stories, Task Lists, and associated Points and illustrate on Burn Down Chart.</li>
<li>42.	The aggregation of the Projects, Stories, and Tasks List will occur in real time. </li>
<li>43.	The system shall have the ability to export all data, i.e., charts, tables, visualizations, etc., to Excel, PDF, JPEG, PowerPoint, etc. </li>
<li>44.	The system shall have the ability to format the data for printing purposes.</li>
<li>45.	The system shall have the ability to obtain the average points completed within any given time frame.</li>
<li>46.	The Burndown Chart will have the ability to aggregate the Total Task Per User.</li>
<li>47.	The Burndown Chart will have the ability to aggregate the Total Assigned Points Per User.</li>
<li>48.	The Burndown Chart will have the ability to aggregate the Total Points Completed Per User. </li>
<li>49.	The Burndown Chart will have the ability to aggregate the above information as it pertains to Sprints.</li>
<li>50.	The Burndown Chart will have the ability to count and sum the Total New Projects created per User. </li>
<li>51.	The Burndown Chart will have the ability to count and sum the Total New Stories created per User. </li>
<li>52.	The Burndown Chart will have the ability to count and sum the Total New Tasks created per User. </li>
<li>53.	The Burndown Chart will have the ability to count and sum the Total Modifications Made to a Project per User.</li>
<li>54.	The Burndown Chart will have the ability to count and sum the Total Modifications Made to a Story per User.</li>
<li>55.	The Burndown Chart will have the ability to count and sum the Total Modifications Made to the Task Lis per User.</li>
<li>56.	The Burndown Chart will have the ability to determine the velocity of points (average) completed per day, week, month, and year.</li>
 
 <br>
<a id="Database"><u><b>Database</b><br/></u></a>
<br>
<li>57.	The system shall be able to link directly into a database to extract and write data.</li>
<li>58.	The system shall have redundancies in place to restore from a back-up or last know good save.</li>
</ul>

<br/>
<div>
<a id="Functional Requirements"><h3><b><li>Functional Requirements</li></b></h3></a>
<ul>
     <li><b>FR1</b>
        <br>
        User accesses website URL
     </li>
     <li><b>FR2</b>
         <br>
         User Creates account based on their personal employee information.
     </li>
     <li><b>FR3</b>
        <br>
        User can retrieve password through employee email (?)
     </li>
     <li><b>FR4</b>
         <br>
         Web application displays "existing projects" page after user login. 
     </li>
     <li><b>FR5</b>
          <br>
          User can select any existing project to view
     </li>
     <li><b>FR6</b>
         <br>
         User accesses their team's page and can modify the task cards
      </li>
      <li><b>FR7</b>
        <br>
        User can create task card that includes: points, person assigned to it, type of task, details
      </li>
      <li><b>FR8</b>
        <br>
        User can drag and drop task card into the appropriate section of the project
      </li>
      <li><b>FR9</b>
         <br>
         User can delete task card
      </li>
      <li><b>FR10</b>
         <br>
         User can view analysis chart to review progress and estimated completion time
      </li>
      <li><b>FR11</b>
          <br>
         Administrator access URL
      </li>
      <li><b>FR12</b>
         <br>
         Admin has ability to create admin account
      </li>
      <li><b>FR13</b>
          <br>
          Admin can initialize employee accounts
       </li>
      <li><b>FR14</b>
          <br>
          Admin can create new projects: REQUIREMENTS 
      </li>
      <li><b>FR15</b>
            <br>
          Admin can delete projects
       </li>
       <li><b>FR16</b>
          <br>
          Admin can create teams
        </li>
</ul>
</div>

<a id="Diagrams"><h3><b><li>Diagrams</li></b></h3></a>
<pre><b>Use Case Diagram</b></pre>
<img src="https://cdn.discordapp.com/attachments/489227896909594628/492516674134605864/Scrum_Diagram.jpeg">
<pre><b>Wireframe</b></pre>
<img src="https://vectr.com/mnutter5/e10Axd5Z13.svg?width=640&height=640&select=c6bA26mF">
</ol>