# **Team Meeting 11.18**
_WHEN:_ Saturday, November 18th @ 4pm
_PURPOSE:_ Work on Error handling and integration with parser module 
_ATTENDANCE:_ Sophia Jacob, Anna Lin, Nimra Syed, Navya Nittala, Kusuma Murthy, Reeny Huang

We met on Discord and split into our two groups to work on the Error class and parser. The Parser group worked on the error handling for division by 0. There was discussion about moving division by 0 to the evaluate class after discussion with the TA, however this was decided to be the last resort. Additionally, another iterating for loop needs to be added to check if it hits a second number. They also worked on the sequence of characters to ensure good input. The error class group worked on the error handling module and worked on fixing the integration between the parser class and error handling. There was discussion on how to structure it. 


# **Team Meeting 11.15**
_WHEN:_ Wednesday, November 15th @ 4pm
_PURPOSE:_ Begin Brainstorming and Coding Parser Module
_ATTENDANCE:_ Sophia Jacob, Anna Lin, Nimra Syed, Navya Nittala, Kusuma Murthy, Reeny Huang

We completed the Evaluate and Tokenizer classes and allowed so that the Main class calls to the Tokens class and it gives a vector that Evaluate class evaluates. We did some test cases and the user needs to input their expression and it gives the output. During this meeting we brainstormed ideas and started working on the Parser module. Everyone downloaded the "Prettier" extension on Visual Studio Code to ensure that we have the formatting and style throughout the project. We also talked about the requirements of our code based on the document the Professor has on Canvas and finally our schedule for the next 2 weeks. We also created a list of questions to get answered from this discussion. 

# **Team Meeting 11.10**
_WHEN:_ Saturday, November 11th @ 2:30pm
_PURPOSE:_ Continue Coding Evaluate and Tokenizer Modules
_ATTENDANCE:_ Sophia Jacob, Anna Lin, Nimra Syed, Navya Nittala, Kusuma Murthy

We met on Discord and split into our two groups to continue working on the Evaluate and Tokenizer modules. 
The Evaluate group worked on the evaluate.h evaluate.cpp, and MakeFile programs. The Evaluate class file contains methods to check if a string is an operator (isOperator), determine the precedence of an operator (getPrecedence), evaluate an expression (evaluateExpression), and handle the remaining operations (evaluateRemaining). The methods are implemented, with the main logic in evaluateExpression. The algorithm uses two stacks (operands and operators) to process the expression and calculate the result. It handles operators with different precedences and parentheses. Several test cases were also created using the Evaluate class to ensure correct functionality. The current version of evaluate.cpp and evaluate.h were uploaded to GitHub.
The Tokenizer group completed the main which takes in the input, created a new tokenizer.h file which created a class template, and a tokenizer.cpp file which iterates through the user input and stores it into a vector. Currently, the issue of, for example, 10 being considered as ‘1’, and ‘0’ instead of ‘10’ is being addressed. Right now the program works according to the fact that there is good user input which has spaces in between numbers. 

Based on the current functionality of both the Evaluate and Tokenizer modules we decided that the parser module needs to 
1. Check if valid input (no divide by 0 or off parenthesis)
2. Take out unnecessary signs because evaluate class cannot handle that such as: +(-2) should become (-2) before it goes to evaluate class and -(+1) should become (-1) before it goes to evaluate class

# **Team Meeting 11.10**
_WHEN:_ Friday, November 10th @ 5pm
_PURPOSE:_ Finalize Part 3: Software Architecture document
_ATTENDANCE:_ Sophia Jacob, Anna Lin, Nimra Syed, Navya Nittala, Kusuma Murthy

We reviewed and made final changed on the Software Architecture document according to TA guidance. Sophia committed the document to GitHub and submitted it. 

# **Team Meeting 11.08**
_WHEN:_ Wednesday, November 8th @ 4pm
_PURPOSE:_ Begin Coding 
_ATTENDANCE:_ Sophia Jacob, Anna Lin, Reeny Huang, Nimra Syed, Navya Nittala, Kusuma Murthy

We split into two groups to work on the Evaluate module (Sophia, Navya, and Anna) and Tokenizer module (Kusuma, Nimra, and Reeny). 
We used Live Share to collaborate on Visual Studio Code. 

# **Team Meeting 11.03**
_WHEN:_ Friday, November 3rd @ 7:00pm
_PURPOSE:_ Finish Part 3: Software Architecture document
_ATTENDANCE:_ Sophia Jacob, Anna Lin, Reeny Huang, Nimra Syed, Navya Nittala

We completed part 3 of the project, the Software Architecture document. 
We decided to pursue a Layered architectural style for our program. 

# **Team Meeting 10.13**
_WHEN:_ Friday, October 13th @ 5:30pm
_PURPOSE:_ Finish Part 2: Software Requirements Specifications document
_ATTENDANCE:_ Sophia Jacob, Anna Lin, Reeny Huang, Nimra Syed

We revised the Software Requirements Specifications section on "Classifications of Functional Requirements" and cleaned up the formatting.

# **Team Meeting 10.07**
_WHEN:_ Saturday, October 7th @ 2pm 
_PURPOSE:_ Begin Part 2: Software Requirements Specifications document 
_ATTENDANCE:_ Navya Nittala, Sophia Jacob, Kusuma Murthy, Anna Lin, Reeny Huang, Nimra Syed

We completed the Software Requirements Specifications document and created a list of questions that we had to for Sophia to ask Professor Saiedian. 

Tasks:
Anna: Organize document
Sophia: Clarify questions w/ professor

NEXT MEETING: Friday, October 13th @ 4PM 
- Navya and Kusuma will be out of town. 
 
# **Team Meeting 9.29**
_WHEN:_ Friday, September 29th @ 4:30pm 
_PURPOSE:_ Complete extra credit quiz
_ATTENDANCE:_ Navya Nittala, Sophia Jacob, Kusuma Murthy, Anna Lin, Reeny Huang, Nimra Syed

We worked together to complete the extra credit quiz. 

# **Team Meeting 9.22**
_WHEN:_ Friday, September 22nd @ 8pm 
_PURPOSE:_ Finalize Project Plan and submit.
_ATTENDANCE:_ Navya Nittala, Sophia Jacob, Kusuma Murthy, Anna Lin, Reeny Huang, Nimra Syed

Nimra asked Professor Saiedian for some clarification on some questions we had, so we went over his advice and made changed accordingly. 
We finalized our Project Plan by editing out blue text, deleting brackets, proof reading for submission. 
We posted it onto our GitHub Repo. 
Sophia submitted the link to the assignment in Canvas. 

NEXT MEETING: September 29th @ 5:00PM

# **Team Meeting 9.15**

_WHEN:_ Friday, September 15th @ 5:30pm
_PURPOSE:_ Setup Meeting Logs and complete Part 1: The Project Plan
_ATTENDANCE:_ Navya Nittala, Sophia Jacob, Kusuma Murthy, Anna Lin, Reeny Huang

Nimra Syed is currently on a flight, so we will update her on the meeting afterwards and she will have these notes to look back on. 
We figured out how to create meeting logs and pages in GitHub to document our meetings more effectively. 
We worked on completing Part 1: The Project Plan (3-5).

Also decided on the detailed responsibilities for each role. 
#### Project Administrator: Sophia Jacob
Responsible For:
- Setting up and managing team meetings.
- Ensuring that project deliverables are submitted in a timely manner and deadlines are met.
- Create a planned agenda for meetings that adhere to the guidelines of the project.
- Collaborate with other team members for completing project artifacts/deliverables, such as the development of the Arithmetic Parser code.
- Streamline communication between the TA, Professor, and team members. Main point of contact.
#### Quality Assurance Engineer: Kusuma Murthy
Responsible For:
- Identifying and setting requirements according to the requirements document.
- Establishing project features and attributes.
- Making sure system requirements are met.
- Work with the Scrum Master to ensure that the team is within the scope of the requirements established.
- Collaborating with other team members to help meet project artifact/deliverable deadlines.
#### Configuration Management Engineer: Nimra Syed
Responsible For:
- Test base cases and unique cases of the project.
- Unit Testing
- Compiling all project deliverables and reviewing them.
- Reporting technical issues and identifying bugs in code.
- Deciding which software application/tools are necessary for the team’s development process.
- Work with the QA to ensure software decisions align with project requirements
#### Scrum Master: Navya Nittala
Responsible For:
- Taking and posting notes for each meeting.
- Organize team member availability to ensure attendance at meetings.
- Manages the GitHub page.
- Identify and report possible improvements on the project.
- Assist the Software Developer to produce and structure the program.  
- Resolve any team conflicts.
#### Software Developer: Reeny Huang
Responsible For:
- Review requirements and structure the program.
- Produce clean, efficient code based on specifications.
- Integrate software components and third-party programs.
- Verify and deploy programs and systems.
- Troubleshoot, debug and upgrade existing software.
#### User Experience Designer: Anna Lin
Responsible For:
- Guaranteeing that the program output is well-formatted and readable.
- Looks for and notes all base cases and unique cases to the project.
- Testing the user software and ensuring there is no vulnerabilities present in the software
- Responsible for working with the Configuration Manager to create a solution for the vulnerabilities.
- Ensures overall project deliverables have organized and well-formatted content.

We decided on the company name. 
COMPANY NAME: 
SN2ARK CO.

TASKS: 
Anna: Delete blue text/organize project plan 
Sophia: Clarify questions with professor 
Navya: Compile previous meeting notes 
Everyone: Push "Hello World" to the git repository before next meeting

NEXT MEETING: Friday, September 22nd @ 5pm 

# **Team Meeting 9.13**

_WHEN_: Wednesday, September 13th @ 4:30pm 
_PURPOSE:_ Second team meeting, start working on Project Plan
_ATTENDANCE:_ Navya Nittala, Sophia Jacob, Kusuma Murthy, Anna Lin, Reeny Huang, Nimra Syed (virtually)

We started working on part one of the project, the project plan. We completed the introduction and project overview. 

NEXT MEETING: Friday, September 15th @ 5:30pm

# **Team Meeting 9.08**

_WHEN:_ Friday, September 8th @ 5pm
_PURPOSE:_ First team meeting, set up GitHub Repository
_ATTENDANCE:_ Navya Nittala, Sophia Jacob, Kusuma Murthy, Anna Lin, Reeny Huang, Nimra Syed

We met on zoom to accommodate everyones schedules. 
Kusuma started the GitHub Repository and sent us all invites to be Collaborators on the project. 
We decided on the roles for each person. 

ROLES: 
Sophia Jacob: Project Leader or Administrator
Kusuma: Quality Assurance Engineer - Think of requirements, like product owner
Nimra: Configuration Management Engineer 
Navya Nittala: Scrum Master
Reeny: Developer 
Anna: User Experience Designer/Tester - Errors, testing, aesthetic 

TASKS: 
Everyone: Fill out the When2Meet - https://www.when2meet.com/?21270741-BlHU6

NEXT MEETING: Wednesday, September 13th @ 4:30pm