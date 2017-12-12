## **I. User to User Relationships**

User1 : Professor
1. with students: Create class for student to join, navigate to students' portfolio, view students' stock, show professor id in students' class list
2. with admin: View the portfolio admin creates, modify or delete the portfolio

User2: Students
1. with professors: join or drop a class, create portfolios for professor to view in the respective class, view professors' sample portfolios, view course professors
2. with students: If enrolled in the same class, view the portfolio other students creates and make comments

User3: Admin
1. with professors: view, modify or delete professors' class, portfolios and stocks
2. with students: view, modify or delete students' portfolios and stocks

User4: TA
1. with professors: can view each class and all portfolios of all professors
2. with students: can view each class and all portfolios of all students and make comments

User5: Manager
1. with everyone: Organize trading competitions that everyone can attend

## **Test User to User Relationships**

For Professor (Alice/Alice)
1. While logged in as professor, create a class for the students to join
2. Go to the class and view portfolios created by students
3. Modify or delete class and class description for students
4. Modify or delete students' stock

For Student (Bob/Bob)
1. While logged in as students, check if the professor's id is on the class title

For Admin (Charlie/Charlie)
1. While logged in as admin, delete a professor or a student user

For TA (dan/dan)
1. While logged in as TA, check if can view class, portfolio and stock of every professor and student

## II. User to Domain Relationships

User1: professor 
1. CRUD classes
2. CRUD portfolios
3. CRUD stocks

User2: student
1. join classes/drop classes
2. create portfolios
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
2. CRUD portfolio
3. CRUD stock
4. CRUD class

For TA:
1. view classes
2. view stocks
3. view portfolios

Some test screenshots
<img width="1201" alt="screen shot 2017-12-11 at 2 07 37 pm" src="https://user-images.githubusercontent.com/28968470/33849306-433d053e-de7e-11e7-800a-a7674032d7dd.png">
<img width="393" alt="screen shot 2017-12-11 at 2 07 48 pm" src="https://user-images.githubusercontent.com/28968470/33849313-45617246-de7e-11e7-8206-6d23d79a6475.png">
<img width="414" alt="screen shot 2017-12-11 at 2 08 25 pm" src="https://user-images.githubusercontent.com/28968470/33849314-48197cfe-de7e-11e7-87c8-a2bc4cb117aa.png">
<img width="588" alt="screen shot 2017-12-11 at 2 08 57 pm" src="https://user-images.githubusercontent.com/28968470/33849318-4ad1585e-de7e-11e7-8da0-dc35ae11e6eb.png">
<img width="583" alt="screen shot 2017-12-11 at 2 09 09 pm" src="https://user-images.githubusercontent.com/28968470/33849321-4c4aa1ea-de7e-11e7-9bab-96bf7baed628.png">
<img width="852" alt="screen shot 2017-12-11 at 2 10 00 pm" src="https://user-images.githubusercontent.com/28968470/33849323-4d4238c4-de7e-11e7-96bb-a374434b6ebd.png">
<img width="845" alt="screen shot 2017-12-11 at 2 11 12 pm" src="https://user-images.githubusercontent.com/28968470/33849328-4e79eebc-de7e-11e7-983a-05e7d1885ebc.png">
