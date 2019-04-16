# User Stories

## Iteration 1

### Title: Accurate Text-to-Speech Bot
* Priority: 2
* Unit (Story Points): 30
* Description: Program should be able to take user audio input from the microphone and accurately convert it to text format. 

### Title: Unique Resume Templates
* Priority: 7
* Unit (Story Points): 3
* Description: Provide users with a variety of unique resume templates to help them stand out.

### Title: Background Noise/Microphone Quality
* Priority: 8
* Unit (Story Points): 10
* Description: Program should be able to distinguish the user's voice from background noise. Microphone quality should not degrade the performance of the bot.

## Iteration 2

### Title: Displaying Questions for User Input and User Responses
* Priority: 5
* Unit (Story Points): 20
* Description: The program should display questions to obtain user input in text bubbles on the left side of the screen and user responses in text bubbles on the right side of the screen. There should be a maximum of five text bubbles on each side and the text within each bubble should shift up to make room for the next question/answer set.

### Title: Resume Sections
* Priority: 6
* Unit (Story Points): 20
* Description: Enable the user to describe each of their sections within their resume with a bulleted list of descriptions for each project, work experience, etc. 

### Title: Aesthetics
* Priority: 11
* Unit (Story Points): 3
* Description: Web page should be welcoming and colorful and should include a coherent color scheme that is not black and white. 

## Iteration 3

### Title: Web App Integration 
* Priority: 1
* Unit (Story Points): 47 
* Description: The application should be accessible to the user without downloading any software. Make sure the server is secure (https) to allow for user preferences with microphone access to be saved.  

### Title: Review and Edit Resume 
* Priority: 3
* Unit (Story Points): 5
* Description: Allow users to edit their resumes before it is finalized and changed to pdf if there are any errors.

### Title: Output Resume as PDF 
* Priority: 4
* Unit (Story Points): 9
* Description: Output final resume as a pdf file that the user can print straight from the web browser. 

### Title: User Accounts
* Priority: 9
* Unit (Story Points): 40 
* Description: Implement a database to allow users to create an account to store multiple resumes that they can make.

### Title: Add Links to Resume
* Priority: 10
* Unit (Story Points): 2 
* Description: Allow users to embed hyperlinks to their personal website, LinkedIn profile, GitHub, etc.

## Breaking Down Complex User Stories
### Web App Integration (1)
**Task A: Install and run Apache on VM **
Apache will allow our VM to act as a server for the website. Make sure that the OpenStackVM interface allows for http (port 80) requests to the VM. 

**Task B: Make file paths relative**
Files should be placed in the "/var/www/html/" path and all references to images, files, etc. within the source code must be relative. 

**Task C: Make website HTTPS**
Server must be secure so that it saves the user's microphone permissions. Create a self-signed certificate with OpenSSL and configure our Apache server to host this certificate. 

### Displaying Questions for User Input and User Responses (5)
** Task A: Create data structures for storing questions and answers**
These structures must be dynamic because the questions can change based on resume type. Use arrays in JS to initialize and update. 

** Task B: Make CSS for displaying interview**
Design a user-friendly interface that displays the questions and recorded answers during the interview. Should look similar to a "text conversation" on iMessage. 

** Task C: Update the interface as questions are asked **
Make the program update the displayed bubbles as the interview is conducted. JS heavy. 

** Task D: Store and send array of question answers to next page**
Transition between HTML pages while maintaining the answers from the interview. 

