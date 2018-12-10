![image](https://github.com/JacksonNi/cs5200_fall2018_BMF/blob/master/final_uml.jpg)

This diagram shows the visualization design of our system. 

We have four roles(coach, player, fan, faculty), one admin and one anonymous user. Admin has highest authorization in the whole system and coach could determine the player. Fans could search and watch news for free, but they have to pay for looking for some specific info. Also, they can follow some clubs and players which they like. And the main duty of Faculty is to manage tournament and integrate seasons info. When an anonymous user visit our system, they have to register first and to browse free info, but they can't follow clubs and players.

When users want to search, in general cases, the first thing they want to know is which club took part in which tournament. And then they have to choose season and learn some specific info such as results, matches and etc. So, we decided to arrange classes, club, tournament, season and match, in this sequence.

In order to enrich our system, we added some detailed classes like lineups and news which could help users to learn well. We used enumeration class for position. Because the type of players' position in a match are fixed.