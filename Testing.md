## Instruction to test the project application
### 1. First, the back-end has been deployed in AWS (cs5200_fall2018_bmf folder here is just for you to check). For the front-end, download the front-end file(react-client folder). To run the react project, follow the README.md in the folder react-client

### 2. To test the application, please follow the steps carefully, all the inputs here do not have any quotation marks:
**(1) Open a browser, input ‘localhost:3000’, then you can see a login/register page like the figure 1:**
![figure1](https://github.com/JacksonNi/cs5200_fall2018_BMF/blob/master/photo/fig1_login.png)
<br>
<p align="center">Figure1</p>

**(2)Enter the management system as admin** <br>
**_[Satisfied Testing Requirement (8,9,10,11)]_** <br>
① Login in the management system as Admin by pressing the button ‘Login’ in the login/register page. Before that, input the information in the text boxes:<br>
Username: Admin, Password: iamadmin<br>
(These data have been saved in mysql before)<br>
Now, you will be directly to page of admin, where the profile of admin and some functions are shown,<br>
② In the new page, press the button ‘List All Users’, all the users will show on the bottom in the form of list. Then, press ‘Log out’ to go back to login/register page<br>
③ Repeat the step①, enter the admin page again. As shown in figure2, by inputting the information and pressing the button ‘Create’, create a new role(player) with information:<br>
Name: rose, UserName: rose, Password: iamrose, Type: player<br>
![imagine](https://github.com/JacksonNi/cs5200_fall2018_BMF/blob/master/photo/fig2_adminCreate.png)
<p align="center">Figur2</p>
Back to the mysql that we use, we can find a role with same information in the table User. <br>
④ On the other hand, back to the page of Admin, search role with name ‘rose’ by pressing the button ‘Search’, the one left to the button ‘List All Users’, the information will show below. <br>
⑤ At the same time, there are two buttons ‘update’ and ‘delete’ left to the information. By pressing the button ‘delete’, the role will be removed from the back-end database, which can be also checked in the mysql.<br>
⑥ Click the button ‘Log out’, you will go back to the login/register page. <br>

**(3)Enter the management system as anonymous<br>**
Click the button below ‘announcement’, you will be directly to a new page, where you can see the news as anonymous role since you have not registered in the Management System. The only priviledge for an anonymous role is to read some news about soccer.<br>
Then, back to the login/register page after clicking the button ‘Log out’<br>

**(4) Next, enter the soccer management system as a player.** <br>
_**[Satisfied testing requirement for user could have different authorizations**]_ <br>
① Login in the management system as Player by pressing the button ‘Login’ in the login/register page. Before that, input the information in the text boxes:Username(These data have been saved in mysql before): pele, Password: iampele<br>
Then, we will be directly to a new page with title ‘player’<br>
② In the page ’player’, there are many text boxes showing the basic profile of a player, such as Name, User Name, Password, Date of Birth, Gender, Nationality, Height, Weight, Jersey Number, Position. Edit the value of these text boxes and press the button ‘Update’, the profile will be updated in the database. In fact, what we do here is edit the Jersey Number as 28 and press the ‘Update’.<br>
![fig12](https://github.com/JacksonNi/cs5200_fall2018_BMF/blob/master/photo/fig13_playerUpdate.png)
<p align="center">Figure3</p>

**(5) Next, enter the soccer management system as a fan.** <br>
_**[Satisfied Testing Requirement (1,4,5)]**_ <br>
① Register a fan role by choosing the role in the rolling bar as ‘fan’ and pressing the button ‘Register’. Before that, input the username and password whatever you want. In fact, what we here input is:<br>
Username: bob, Password: iambob<br>
② After entering the new page, we also the profile information of that fan and some functions, such as following a club and a player as a fan.<br>
③ By inputting the club name in the text box and pressing the right button ‘follow’, a fan will follow that club. Press the button ’List All Clubs’, the corresponding clubs’ names will show under the text ‘Club Name’. By inputting the player name in the text box and pressing the right button ‘follow’, a fan will follow that player. Press the button ’List All Players’, the corresponding players’ names will show under the text ‘Player Name’.
In fact, what we do in this part during the testing process is:<br>
Input the club name ‘AS Monaco’, press ‘Follow’ and ‘List All Clubs’, then ‘AS Monaco’ will show under ‘Club Name’. Then, Input the club name ‘FC Barcelona’, press ‘follow’ and ‘List All Clubs’, then ‘FC Barcelona’ will show under ‘AS Monaco’.<br>
![fig3](https://github.com/JacksonNi/cs5200_fall2018_BMF/blob/master/photo/fig3_fanFollowed.png)
<p align="center">Figure4</p>
Input the player name ‘pele’, press ‘Follow’ and ‘List All Players’, then ‘pele’ will show under ‘Player Name’. Then, Input the player name ‘jemerson’, press ‘follow’ and ‘List All Players’, then ‘jemerson’ will show under ‘pele’. <br>

![fig4](https://github.com/JacksonNi/cs5200_fall2018_BMF/blob/master/photo/fig4_FollowedList.png)
<p align="center">Figure5</p>
④. Press ‘Log out’ to exit and go back to login/register page.<br>

(6)Next, enter the soccer management system as a coach<br>
**_[Satisfied Testing Requirement (2,3,6,7)]_** <br>
① Register a coach role by choosing the role in the rolling bar as ‘coach’ and pressing the button ‘Register’. Before that, input the username and password whatever you want. In fact, what we here input is:
Username: Mike, Password: iammike <br>
![fig5](https://github.com/JacksonNi/cs5200_fall2018_BMF/blob/master/photo/fig5_createCoach.png)
<p align="center">Figure6</p>
② After entering the new page, we also the profile information of that coach. By inputting the tournament name in text box and press the button ‘Search’, the corresponding tournament information will show in the new page. In fact, what we do here is to input ‘Premier League’ as tournament and press ’Search’. The new page with title ‘tournament’ will show the information about ‘Premier League’ and has a function to search season. <br>

![fig6](https://github.com/JacksonNi/cs5200_fall2018_BMF/blob/master/photo/fig6_searchTournament.png)
<p align="center">Figure7</p>

③ In the ‘tournament’ page, by inputting the season name in text box and press the button ‘Search’ , the relevant season information will show in the new page. In fact, what we do here is input ‘Premier League 18/19’ as season and press ’Search’. The new page with title ‘season’ will show the information about the season ‘Premier League 18/19’ and has a function to search matches. <br>
![fig7](https://github.com/JacksonNi/cs5200_fall2018_BMF/blob/master/photo/fig7_tournament.png)
<p align="center">Figure8</p>

④ In the new ‘season’ page, there is a button ‘Search Matches’. Press this button, we can get all the match information list about that season in another new page with title ‘match'. <br>
![fig8](https://github.com/JacksonNi/cs5200_fall2018_BMF/blob/master/photo/fig9_season.png)
<p align="center">Figure9</p>

⑤ In the ‘match’ page, there are two buttons: Home info and Away, at the right of each line. Press one of them, we can get different information. In fact, what we do here is to press ‘Home Info’ at the first line. Then, we will be directed to a new page with title ‘home’. <br>
![fig9](https://github.com/JacksonNi/cs5200_fall2018_BMF/blob/master/photo/fig10_searchMatches.png)
<p align="center">Figure10</p>

⑥ In the ‘home’ page, a line will show relevant information and a button ’Get Lineups’ is on the bottom of the information. Press the ‘Get Lineups’, then, many lines of lineups will show at the bottom of Get Lineups. <br>
![fig10](https://github.com/JacksonNi/cs5200_fall2018_BMF/blob/master/photo/fig11_getHomeClubInfo.png)
<p align="center">Figure11</p>

⑦ At the end of lineup information, there is a blank line and a button ‘Create’. Fill in the information of lineup and press ‘Create’, a new lineup will be created in the database. In fact, what we do is input the information of lineup: <br>
Position: Right back, Player ID: sr:plaer:12345 <br>
Press ‘Create’, a new lineup is created. <br>
![fig11](https://github.com/JacksonNi/cs5200_fall2018_BMF/blob/master/photo/fig12_addLineups.png)
<p align="center">Figure12</p>

(7) In fact, we also have role faculty in the database, but we do not add many functions about faculty in the front-end since we think all the requirement of projected has be satisfied by the steps above and time is limited for us to do more in the front-end.<br>

## Testing Requirements
### 1. A user related to another user
Fan could follow their favorite players <br>
### 2. A user searches for a list of domain objects that match a criteria
Search Club by clubName <br>
Search Tournament by tournamentName <br>
Search Season by seasonName
### 3. A user views details of a particular domain object listed in the search results 
Clicking on a particular Season displays more details of the season such as scheduled, played etc. <br>
Clicking on a particular Club displays more details of the club such as country, venue and cityName.
### 4. A user views all domain objects related to the user 
Fans could see all their followed clubs in their profile page <br>
### 5. A user views all other users related to the user 
Fans sees all their favorite soccer players in their profile page
### 6. A user related to a domain object 
Coach creates lineups for different matches <br>
Faculty creates several Tournament with different seasons
### 7. A domain object related to another domain object
Add lineups to a match <br>
Add seasons to a tournament <br>
Add matches to a season <br>
Add club season goals to a season <br>
Add club season results to a season
### 8. An admin creates a user 
### 9. An admin lists all users
### 10. An admin edits/updates a particular user 
### 11. An admin removes a user  