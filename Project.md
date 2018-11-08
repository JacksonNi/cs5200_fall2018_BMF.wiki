# Project Description
## 1. Problem statement:<br>
For a soccer tournament, there is no good management system to help the relevant people (tournament faculty, coach, player, etc.)  to know the necessary information easily. And this system will help them work better.<br>
## 2. Proposed solution:<br>
Create a soccer team management system to help operate the soccer tournament well. For instance, coach can read the information about players and matches by this system. Player can know the information about matches by this system. Fans can know the news about the match by this system.<br>

## 3. Potential domain objects:<br> 
(1) Club<br> 
**Relations with other domain objects**: <br> 
Each club has its own club jersey(object)<br> 
Each club joins a tournament(object)<br> 
(2) Tournament<br> 
**Relations with other domain objects**: <br> 
Many clubs(object) join a tournament<br> 
One tournament has many seasons(object)<br> 
(3) Season<br> 
**Relations with other domain objects**: <br> 
One tournament(object) has many seasons<br> 
Season has a club season goal(object)<br> 
Season has a club season results(object)<br>
Season has many matches(object)<br> 
(4) Match<br> 
**Relations with other domain objects**: <br> 
Season(object) has many matches<br>
Match has competitor(object) and news(object)<br> 
(5) Competitor<br> 
**Relations with other domain objects**: <br> 
Match(object) has competitor<br> 
Competitor has lineups(object)<br> 

## 4. Potential human users:<br> 
(1) Faculty, the tournament faculty<br> 
**Goals that manager can accomplish by using this Management System**:<br> 
Create/Read/Update/Delete the information about tournament, match<br> 
Read/Update the information about club<br> 
Read/Update the information of all users<br> 
**Relations with other users**:<br> 
Faculty can read and update the information of coach<br> 
Faculty can read and update the information of player<br> 
Faculty can read and update the information of fan<br> 
**Relations with domain objects**:<br> 
Faculty operate tournament(object)<br> 
Faculty can determine other object related to tournament, such as season and match<br> 
<br> 
(2) Coach:<br> 
**Goals that coach can accomplish by using this Management System**:<br> 
Read the information about club, tournament, match<br> 
Read the information about faulty, fan<br> 
Read/Update the information of player, coach<br> 
**Relations with other users**:<br> 
Coach can know the information of fan and faculty<br> 
Coach can determine the roles of players in the match, such as who can be starting player or substitute<br> 
Coach can be followed by fan<br>
**Relations with domain objects**:<br> 
Each club(object) has a coach<br> 
Coach can determine some object related to the club such as the lineups(object) in the match<br> 
<br> 
(3) Player:<br> 
**Goals that player can accomplish by using this Management System**:<br> 
Read the information about club, tournament, match<br> 
Read the information about coach, faulty, fan<br> 
Read/Update the information of player<br> 
**Relations with other users**:<br> 
Player is determined by coach<br> 
Player can be followed by fan<br> 
**Relations with domain objects**:<br> 
Role(object) show the role information of player<br> 
Information of player will be shown in the lineups(object)<br> 
<br> 
(4) Fan:<br> 
**Goals that fan can accomplish by using this Management System**:<br> 
Read the information about club, tournament, match<br> 
Read the information about coach, faculty, player<br> 
Read/update the information of fan
Follow coach or players<br> 
**Relations with other users**:<br> 
Fan can follow the coach<br> 
Fan can follow the player<br> 
**Relations with domain objects**:<br> 
Fan user will pay attention to the object: tournament, match<br> 
Fan user can follow club(object)<br> 

## 5.API used in the project:
We will get our data from a API provided by https://developer.sportradar.com/docs/read/football_soccer/Soccer_v3#soccer-v3-api-map, which contains all the data for leagues, conferences, teams, games, and players. Since we are going to build a soccer team management system, this API is a perfect fit that we could get almost every piece of data we want for our own database. We will use HTTP request to acquire those data, then apply data processed to fit our own database schema. Here, we separate those data for two parts, one is the basic data such as team info, player info etc., the other is the dynamic data such as match info, which would be updated almost every day. For static data, we will store them into our own database locally and manually during the development of our database, since we might have to do some change to those data. For dynamic data, we will acquire them remotely from our back-end to keep track of the update.  

