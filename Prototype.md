I. User to User Relationships

User1 : Professor
1. with students: Create class for student to join, navigate to students' portfolio, view and make changes to the students' stock, show professor name/id in students' class list
2. with admin: View the portfolio admin creates, modify or delete the portfolio

Test steps:
1. While logged in as professor, create a class for the student to join
2. Go to the class and view portfolios created by students
3. Modify or delete class and class description for students
4. Modify or delete students' stock

User2: Students
1. with professors: join or drop a class, create portfolios for professor to view, view professors' sample portfolios
2. with admin: If enrolled in the same class, view the portfolio that admin creates

Test steps:
1. While logged in as students, join a class and drop a class
2. Go to the respective class and view portfolios only in that class. 
4. Modify or delete his/her own stock

User3: Admin
1. with professors: delete professors, modify or delete professors' portfolios and stocks
2. with students: delete students, modify or delete students' portfolios and stocks

Test steps:
1. While logged in as admin, delete a professor or a student user
2. Go to a class and test CRUD portfolios
3. test CRUD stock

II. User to Domain Relationships
