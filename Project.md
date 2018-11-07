# Project Description
## 1. Problem Statement:<br>
For a soccer tournament, there is no good management system to help the relevant people (tournament faculty,coach, player, etc.)  to know the necessary information easily and work better.<br>
## 2. Proposed Solution:<br>
Create a soccer team management system to help operate the soccer tournament well. For instance, coach can read the information about players and matches by this system. Player can know the information about matches by this system. Fans can know the news about the match by this system.<br>

## 3. Potential domain objects:<br> 
(1) Club<br> 
**Relations with other domain objects**: <br> 
Each club has its own club jersey(object)<br> 
Each club joins a tournament(object)<br> 
(2) Tournament<br> 
**Relations with other domain objects**: <br> 
Each club(object) joins a tournament<br> 
Tournament has a season(object)<br> 
(3) Season<br> 
**Relations with other domain objects**: <br> 
Tournament has a season(object)<br> 
Season has a season goal(object)<br> 
Season has a season results(object)<br> 
(4) Match<br> 
**Relations with other domain objects**: <br> 
Match contains a season(object)<br> 
Match has competitor(object) and news(object)<br> 
(5) Competitor<br> 
**Relations with other domain objects**: <br> 
Match(object)  has competitor<br> 
Competitor has lineups(object)<br> 

## 4. Potential human users:<br> 
(1) Faculty, the tournament faculty<br> 
**Goals that manager can accomplish by using this Management System**:<br> 
Create/Read/Update/Delete the information about tournament,match<br> 
Read/Update the information about club<br> 
Read/Update the information of users<br> 
**Relations with other users**:<br> 
Faculty can read and update the information of coach<br> 
Faculty can read and update the information of player<br> 
Faculty can read and update the information of fan<br> 
**Relations with domain objects**:<br> 
Faculty operate tournament(object)<br> 
Faculty can determine other object related to tournament, such as season as match<br> 
<br> 
(2) Coach:<br> 
**Goals that coach can accomplish by using this Management System**:<br> 
Read the information about club, tournament, match<br> 
Read the information about faulty, fan<br> 
Read/Update the information of player, coach<br> 
**Relations with other users**:<br> 
Coach can know the information of fan and faculty<br> 
Coach can determine the roles of players in the match, such as who can be starting player or substitute<br> 
**Relations with domain objects**:<br> 
Each club(object) has a coach<br> 
Coach can determine some object related to the club such the lineups(object) in the match<br> 
<br> 
(3) Player:<br> 
**Goals that player can accomplish by using this Management System**:<br> 
Read the information about club, tournament, match<br> 
Read the information about coach, faulty, fan<br> 
Read/Update the information of players<br> 
**Relations with other users**:<br> 
Player is determined by coach<br> 
Player can be followed by fan<br> 
**Relations with domain objects**:<br> 
Role(object) show the role information of player user<br> 
Information of players will show in the lineups<br> 
<br> 
(4) Fan:<br> 
**Goals that fan can accomplish by using this Management System**:<br> 
Read the information about club, tournament, match<br> 
Read the information about coach, faculty, player<br> 
Follow coach or players<br> 
**Relations with other users**:<br> 
Fan can follow the coach<br> 
Fan can follow the player<br> 
**Relations with domain objects**:<br> 
Fan user will pay attention to the information about object: tournament, match<br> 
Fan user can follow club<br> 

## 5.API used in the project:

