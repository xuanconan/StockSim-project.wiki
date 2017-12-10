I. User to User Relationships

User1 : Professor
Relationships
1. with students: Create class for student to join, navigate to students' portfolio, view and make changes to the students' stock, show professor name/id in students' class list
2. with admin: View the portfolio admin creates, modify or delete the portfolio

User2: Students
1. with professors: join or drop a class, create portfolios for professor to view in the respective class, view professors' sample portfolios, view course professors
2. with admin: If enrolled in the same class, view the portfolio that admin creates

User3: Admin
1. with professors: create professors, view, modify or delete professors' portfolios and stocks
2. with students: create students, view, modify or delete students' portfolios and stocks


II. User to Domain Relationships

User1: professor
1. CRUD classes
2. CRUD portfolios
3. CRUD stocks

User2: student
1. join classes/drop classes
2. create portfolios
3. CRUD stocks

user3: admin
2，CRUD stocks
3. CRUD portfolios


III. Test steps:

For Professor: 
1. While logged in as professor, create a class for the student to join
2. Go to the class and view portfolios created by students
3. Modify or delete class and class description for students
4. Modify or delete students' stock

For Student:
1. While logged in as students, join a class and drop a class, check if the professor's name/id is on the class title
2. Go to the respective class joined and create portfolios in that class. 
4. Go to stock and modify or delete his/her own stock

For Admin:
1. While logged in as admin, delete a professor or a student user
2. CRUD portfolio
3. CRUD stock
