This is the produce for using our web application. 

### //login admin <br>
First, if we login with admin role, we could create, read, update and delete other users(roles). For example, we have an admin in our database and we use the username to login. The application will check admin’s username and password automatically. If the result match the record in our database, admin could login successfully and have the CRUD authorization.

### //CRUD users 8 <br>
By using the searching bar, we can search other users and get their infos. Then, admin could update or delete the user infos. Besides, admin could create a user. For example, admin could add a player into our database. Now, we do not have user named “Angela”. We could add it which the username is “Angela” and the password is “iamangela”. Then, we can have this user in our database. Let search it again……

### //list all role 9<br>
We can see the list all users in this page. Click the button we can get all the users.

### //delete a user 10<br>
We could also delete a user like this. And let us search it again, there is not record for user XXX.

### //Fans follow 1 4 5<br>
Then, we can logout admin and use fans role to test the web application. We could create a new fans account, click the register and set the username is “Bob” and password is “iambob”. And login with this username. Then we can see a fans page with attribute followedClub, followedPlayer. By using the searching bar, we can choose the clubs or players, which we want to follow. And after followed the clubs or players, fans could refresh the page and see the clubs or players list in their page. If they want to see specific info of the club or player. They could click club name or player name.

### //Coach 2 3 6 7 <br>
Same procedure as admin login, we could enter the coach page.
Coach could search several tournament and search seasons for matches.
When coach get the match, they could choose howe or away club to create lineups. At the bottom of this page we can implement this function. …. 