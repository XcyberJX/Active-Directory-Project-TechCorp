# Phase 4 - Key Tasks to Implement
Now that I've set up the environment, designed the hierarchy, and create users and groups I can now begin and complete tasks like delegation of control, user templates, or automate user creation through powershell scripts. 
- Delegation of control: allows you to give admin tasks to users without giving them FULL admin control.
- User Templates: a workflow used to accelerate user creation eliminating manual setup and errors.
- Powershell: automates the repetitive tasks.

## Delegation of Control
Delegation of control is one of the most important tasks in AD. This allows you to give specific users or groups permissions admin control over an OU. For this task I'm going to give the IT staff permission to reset passwords for staff without giving them access to the DC settings.

To navigate to the delegation of control option you first need to right click the HR OU and select the "delegation of control" option. A setup wizard will show up, click next, now you are given the option to select users or groups. 


| Image 1 | Image 2| 
|---------|---------|
|  | ![Alt text](img/image2.png) |







For this task I've selected all of the employees grouped within the IT department then clicked next. You are now shown all of the common task you could give alongside a choice to customize your own. Remember these are tasks that give the user/group permission to make certain changes within ADUC. For this task I gave the group permissions to reset passwords and force password changes. Clicking next shows the final setup details then click finish. Now anyone within the IT group have permission to both reset passwords and force password changes ONLY for users in the HR department.




