<p align="center">
  <img src="https://github.com/MohamedFahman/StudentResultSystem/blob/main/Student.jpg" width="250" height="500" /></p><br>

The `StudentHomeActivity` is a crucial component of the Student Result Management System. It serves as the main screen for students, providing them with access to various features and functionalities.

## Features

The `StudentHomeActivity` offers the following features:

### Display Student Information
The activity retrieves the student's registration number from SharedPreferences and displays it on the screen, allowing the student to easily identify their unique identifier within the system.

### Logout
By clicking the "Logout" button, the user is redirected to the login page (`loginActivity`), allowing them to securely log out from the system and protect their account.

### Personal Information
Clicking on the "Personal Info" section redirects the user to the `personalInfoActivity`, where they can view and edit their personal details. This feature enables students to keep their information up to date and make any necessary changes.

### GPA Tracker
The "GPA Tracker" section provides a link to the `gpaCalculatorActivity`, which allows students to calculate and track their Grade Point Average (GPA). This feature assists students in monitoring their academic performance and understanding their overall progress.
In the GPA Tracker, students can input their expected GPA and the desired target GPA. The system will calculate the required GPA for the remaining courses to achieve the target GPA. This feature helps students set goals and plan their academic performance effectively.

### Add Grades
Clicking on the "Add Grades" section redirects the user to the `AddGradesActivity`, where they can input their expected grades for each course. Students can update their expected grades based on their own assessment. However, the course coordinator has the authority to upload the final grades, which may differ from the expected grades entered by the student. Any changes made by the course coordinator will override the expected grades entered by the student.

### Show Grades
The "Show Grades" section redirects the user to the `ShowGradesActivity`, providing a comprehensive overview of the student's grades for different courses. This feature allows students to review their performance in individual subjects and assess their progress.

## Additional Information

The `StudentHomeActivity` serves as a central hub for students, offering essential functionalities for managing their academic information within the Student Result Management System. It ensures a user-friendly experience and empowers students to stay informed and engaged in their educational journey. The integration of the target GPA calculation and the ability for course coordinators to upload grades add further flexibility and accuracy to the grading process.

