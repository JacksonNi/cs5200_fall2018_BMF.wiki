![image](https://github.com/JacksonNi/cs5200_fall2018_BMF/blob/master/project3_UML.png)

This diagram shows the visualization design of our system. 

We have four roles(coach, player, fan, faculty), one admin and one anonymous user. Admin has highest authorization in the whole system and coach could determine the player. Fans could search and watch news for free, but they have to pay for looking for some specific info. Also, they can follow some clubs and players which they like. Players could fill in their own info and there is a special class (Role) for them to match the different club they play for within different periods. And the main duty of Faculty is to manage tournament and integrate seasons info. When an anonymous user visit our system, they have to agree our terms first and to browse free info, but they can't follow clubs and players.

When users want to search, in general cases, the first thing they want to know is which club took part in which tournament. And then they have to choose season and learn some specific info such as results, matches and etc. So, we decided to arrange classes, club, tournament, season and match, in this sequence.

In order to enrich our system, we added some detailed classes like lineups and news which could help users to learn well. We used enumeration class for jersey and position. Because the type of jersey is fixed which are home, away, goalkeeper and third and the type of players' position in a match are also fixed.