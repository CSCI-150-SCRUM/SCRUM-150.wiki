<!DOCTYPE <!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <title>SCRUM BAG Feature List</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" type="text/css" media="screen" href="main.css" />
    <script src="main.js"></script>
</head>
<body style="background-color:powderblue">
    <h1>Features List</h1>

 
<b>SCRUM Initiative – Business/Functional Requirements</b><br/><br/>

<u><b>Permissions / User Groups</b></u><br/>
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
    <ul><ul></ul>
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
<b><u>Burn Down Chart (refer to Image below for reference)</b></u>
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
<u><b>Database</b><br/></u>
<li>57.	The system shall be able to link directly into a database to extract and write data.</li>
<li>58.	The system shall have redundancies in place to restore from a back-up or last know good save.</li>



</body>
</html>