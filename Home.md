# RPGManagerApp
## Name: Ema Radojcic
## GNo: G00343805

## Project Description
This project is a MEAN stack GMIT project that allows a user to add, edit, delete and show values from a MongoDB database.
This project allows users to create a player for an RPG type game and save the player information to the database.

## Prerequisites 
User must first install node.js and install angular CLI to test
npm install -g @angular/cli

Before serving, you must also install angular animations
npm install @angular/animations@latest --save

The following also must be installed in the terminal 
npm install mongoose
npm install cors

Then, you can serve the project by running ng serve

## Running 
Run the server.js file through the terminal using the node server.js command.<br>
Run the app throughout the cmd prompt using the ng serve command 
The app should appear on localhost:4200

## User Guide
### Login Component 
The opening page is a login component contains a register and login forms. 
The registration forms are where the user is able to create a user name and password which will be saved to the DB.
The Login component will then check the user values against the what is in the database and if it returns successfully then it will send the user to the read component. 
<br>
![](https://i.imgur.com/BcklyI3.jpg)
<br>
### Create Player
To create a player, the user must go to the create component and add in the user details. If any of the fields are left blank then they will glow red or if you enter values less than 100 then an alert will prompt the user to enter a value lower than 100. The form will not submit until these conditions are met. If correct, then the player's data will be added to the database. The player will enter a name which is a string, a level, mana and dex number which cannot go past 100 because the values are stored in a progress bar with a limit of 100. A guild which is a sdrop down and an icon which will be the image associated with the character.
<br>
![](https://i.imgur.com/aVMGB8I.jpg)
<br>
### Read
To see all the player in the DB the user can go to the read component and a list of all player names will show. Once the drop-down is clicked,  all the relevant user information will be shown such as the name, guild, level, mana and dex levels. Players can then be edited or deleted by pressing the buttons located on the bottom of the player details 
<br>
![](https://i.imgur.com/S7roIOb.jpg)
### Edit
To edit players the user must go to the read component and drop down the user details. On pressing the edit button, they will be taken to a page where they can change the values of the player accordingly.
<br>
### Delete
To delete players user must go to the read component and drop down the user details. On pressing the delete button, the db will delete the user.
<br>
### Search
<br>
There is a search bar on top of the read component. As the user types, all the user names that contain the characters within the search bar are shown dynamically.<br>
![](https://https://i.imgur.com/lWyzXmF.jpg)

![](https://https://i.imgur.com/91rbQ3g.jpg)