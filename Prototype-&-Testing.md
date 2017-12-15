## **I. User to User Relationships**

User1 : Professor
1. with students: Create class for student to join, navigate to students' portfolio, view students' stock, show professor id in students' class list
2. with admin: View the portfolio admin creates, modify or delete own portfolio
3. with organizer: view portfolios in competition

User2: Students
1. with professors: join or drop a class, create portfolios for professor to view in the respective class, view professors' sample portfolios, view course professors
2. with students: If enrolled in the same class, view the portfolio other people creates and make comments

User3: Admin
1. with professors: view, modify or delete professors, professors' class, portfolios and stocks
2. with students: view, modify or delete students, students' portfolios and stocks
3. with TA: view, modify or delete TA
4. with organizer: view, modify or delete organizer, organizer's competition and portfolios

User4: TA
1. with professors: can view each class and all portfolios of all professors
2. with students: can view each class and all portfolios of all students and make comments
3. with organizer: can view all portfolios in any competition

User5: Organizer
1. with everyone: Organize trading competitions that everyone can attend

User6: Anonymous
1. Can see some news

## **Test User to User Relationships**

For Professor (Alice/Alice)
1. While logged in as professor, create a class for the students to join
2. Go to the class and view portfolios created by students
3. Check that professors can't modify students' portfolios
4. Check that professors can't modify another professor's class
5. Check that professors can't modify competitions

For Student (Bob/Bob)
1. While logged in as students, check if the professor's id is on the class title and can join 1 class and 1 competition
2. Check that students can't modify class information, or view portfolios in other classes
3. Check that students can't modify others' portfolios

For Admin (Charlie/Charlie)
1. While logged in as admin, check if the admin can delete all other users, classes, and portfolios

For TA (dan/dan)
1. While logged in as TA, check if can view all classes, portfolio and stock of every professor and student
2. TA can't modify any class/portfolio 

For Organizer (lucy/lucy)
1. While logged in as organizer, create competitions and check info in the competition 
2. Organizer can't access normal classes

User6: Anonymous
1. Can see some news

## II. User to Domain Relationships

User1: professor 
1. CUD his/her own classes, R all classes
2. CUD his/her own portfolios, R all portfolios
3. CUD his/her own stocks, R all stocks

User2: student
1. join classes/drop classes
2. create/delete own portfolios
3. CRUD stocks

user3: admin
1. CRUD classes
2，CRUD stocks
3. CRUD portfolios

user4: TA
1. view classes
2. view stocks
3. view portfolios

user5: Organizer
1. CRUD own competition
2. R competition portfolios

User6: Anonymous
1. Can see some news

## **Test User Domain Relationships:**

For Professor: 
1. CRUD class
2. CRUD portfolios
3. CRUD Stocks

For Student:
1. While logged in as students, join a class and drop a class
2. Go to the respective class joined and create portfolios in that class. 
4. Go to stock and modify or delete his/her own stock

For Admin:
1. CRUD users
2. CRUD portfolio
3. CRUD stock
4. CRUD class

For TA:
1. view classes
2. view stocks
3. view portfolios

For organizer:
1. CRUD competition
2. view stocks
3. view portfolios

For anonymous:
1. View News


Some test screenshots

1.login page with Boomberg live news 24/7
![screen shot 2017-12-13 at 2 20 30 am](https://user-images.githubusercontent.com/28968470/33926491-5888d6a0-dfac-11e7-9748-9b61dde1a538.png)

2. Register with different roles

![screen shot 2017-12-13 at 2 19 56 am](https://user-images.githubusercontent.com/28968470/33926490-570183a4-dfac-11e7-85f9-535ab4721988.png)

3. After login, your profile page with user's role and classes it's enrolled
![screen shot 2017-12-15 at 3 33 42 pm](https://user-images.githubusercontent.com/28968470/34059546-6bd15748-e1ad-11e7-873f-f3944ce24dde.png)


4. Admin can see all users and their information, and it can delete any user
![screen shot 2017-12-13 at 2 00 51 am](https://user-images.githubusercontent.com/28968470/33926550-9aa81bd6-dfac-11e7-878b-e330fceea4fb.png)

5.Student can only check own class
<img width="588" alt="screen shot 2017-12-11 at 2 08 57 pm" src="https://user-images.githubusercontent.com/28968470/33849318-4ad1585e-de7e-11e7-8da0-dc35ae11e6eb.png">

6.Student can't modify class
<img width="583" alt="screen shot 2017-12-11 at 2 09 09 pm" src="https://user-images.githubusercontent.com/28968470/33849321-4c4aa1ea-de7e-11e7-9bab-96bf7baed628.png">

7. Professor can only modify own class
<img width="852" alt="screen shot 2017-12-11 at 2 10 00 pm" src="https://user-images.githubusercontent.com/28968470/33849323-4d4238c4-de7e-11e7-96bb-a374434b6ebd.png">

8. TA can't do any CUD
<img width="845" alt="screen shot 2017-12-11 at 2 11 12 pm" src="https://user-images.githubusercontent.com/28968470/33849328-4e79eebc-de7e-11e7-983a-05e7d1885ebc.png">

9.Organizer can't check normal class, but only competition
![screen shot 2017-12-13 at 2 27 54 am](https://user-images.githubusercontent.com/28968470/33926721-43a7a9a4-dfad-11e7-93c5-e59900a96abf.png)

10. One can leave comments on others portfolios
<img width="292" alt="screen shot 2017-12-13 at 1 56 11 pm" src="https://user-images.githubusercontent.com/28968470/33956714-6b548b7e-e00d-11e7-984b-87722120ead7.png">

11. Data saved in mLab mongoDB on heroku but currently we have a 503 service unavailable error on heroku. So the problem will be solved while we don't use Google finance API on Heroku as it will run over 500ms. So far we can't find any easy solution to fix the slow Google API.
![screen shot 2017-12-15 at 12 08 54 am](https://user-images.githubusercontent.com/28968470/34027710-76cb8fa0-e12c-11e7-8a6e-4f9e54e90c85.png)
![screen shot 2017-12-14 at 3 15 18 pm](https://user-images.githubusercontent.com/28968470/34012439-bce6e110-e0e1-11e7-9f42-818dd9c36587.png)
![screen shot 2017-12-14 at 11 45 47 pm](https://user-images.githubusercontent.com/28968470/34027735-9bb9f144-e12c-11e7-82df-f309f3d695d8.png)

12. Searching news
![screen shot 2017-12-15 at 12 20 21 pm](https://user-images.githubusercontent.com/28968470/34052932-798a5d5a-e192-11e7-8eea-b0fe344f293a.png)

13. Buy and sell stocks, check current holdings profit
![screen shot 2017-12-14 at 11 38 17 pm](https://user-images.githubusercontent.com/28968470/34027040-1e56d6c6-e128-11e7-8166-8c7c8bcd6815.png)
![screen shot 2017-12-14 at 11 38 43 pm](https://user-images.githubusercontent.com/28968470/34027042-1ff52eba-e128-11e7-9beb-9022da1bf7c5.png)
