Class diagram showing only what the managers should look like and Shifts and WorkDay, which managers are working with.

![Class diagram](https://cloud.githubusercontent.com/assets/13681911/21062916/56e9f732-be53-11e6-8e5d-2f610a5edc62.png)

Understand that all the managers do only what concenrns its instances. That means that a RoleManager only works with Roles, the ScheduleTypeManager only works with the ScheduleTypes and all that they work with = at this point ScheduleShifts. The UserManager then works with Users and all that the User relates with = adding Roles to Users, assigning Schedules to Users and adding ExceptionSchedules to Users (this extends to assigning ExceptionShifts to those assigned ExceptionSchedules).

This simplified model describes how the db should look like and what entities are "managed" by which manager.

![Data model](https://cloud.githubusercontent.com/assets/13681911/21062963/83def788-be53-11e6-9d80-fdc2993635cf.png)

The same data model, only without showing the responsibility of db managers.

![Less described data model](https://cloud.githubusercontent.com/assets/13681911/21062992/ae4fbb7e-be53-11e6-8e2b-a11f5a776364.png)

### Usecase diagram
![](file:///C:/Users/Zubak/Desktop/activityDiagram.PNG)