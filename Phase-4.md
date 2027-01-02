# Phase 4 - Key Tasks to Implement
Now that I've set up the environment, designed the hierarchy, and create users and groups I can now begin and complete tasks like delegation of control, user templates, or automate user creation through powershell scripts. 
- Delegation of control: allows you to give admin tasks to users without giving them FULL admin control.
- User Templates: a workflow used to accelerate user creation eliminating manual setup and errors.
- Powershell: automates the repetitive tasks.

## Delegation of Control
Delegation of control is one of the most important tasks in AD. This allows you to give specific users or groups permissions admin control over an OU. For this task I'm going to give the IT staff permission to reset passwords for staff without giving them access to the DC settings.

To navigate to the delegation of control option you first need to right click the HR OU and select the "delegation of control" option. A setup wizard will show up, click next, now you are given the option to select users or groups. 

- <img width="633" height="714" alt="Screenshot of Delegation Controll" src="https://github.com/user-attachments/assets/c6169114-036f-4940-9254-de98e6c8d92b" />
-  <img width="540" height="407" alt="Seletc users or groups for delegation of control" src="https://github.com/user-attachments/assets/173615b8-7d16-4e46-b401-e29f27991893" />


 For this task I've selected all of the employees grouped within the IT department then clicked next. You are now shown all of the common task you could give alongside a choice to customize your own. Remember these are tasks that give the user/group permission to make certain changes within ADUC. I gave the group permissions to reset passwords and force password changes. Clicking next shows the final setup details then click finish.
 
- <img width="515" height="387" alt="IT group gets delagated control" src="https://github.com/user-attachments/assets/bdf8cfcb-a051-427a-92e3-9d7467fbcc1b" />
- <img width="642" height="508" alt="Giving them the password reset permissions" src="https://github.com/user-attachments/assets/915e0258-9ac7-41e3-92a5-d9dfdd4d0edf" />
- <img width="506" height="397" alt="Complete delagation control for IT group" src="https://github.com/user-attachments/assets/5e7bc15d-0a8a-4401-9154-69b6dfa84346" />

 Now anyone within the IT group have permission to both reset passwords and force password changes ONLY for users in the HR department without admin privileges. To verify of these changes, I would need to login as any of the users grouped in the IT department.  

## User Templates
I wanted to make a simple way for users to be created reducing time and error. A user template, an admin workflow used to accelerate onboarding and reduce manual setup errors. The way it works is when you create a user account AD will automatically duplicate specific group memberships, organizational attributes and account setting from the created template.


To do this first choose the OU you want, for this task, I chose the HR department. Right click HR then click "new" then click "user". You will act as if you are creating a new user.

