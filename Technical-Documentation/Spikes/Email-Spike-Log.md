_Research spike log (Library support for email sending)_
Spike Duration: 8 hrs 

We have identified the need for third-party library support to enable our application to send an email to users for validating their registration, as outlined in User story #21 - Confirm Registration E-mail. To explore this requirement, I created a new branch called "email-research spike" and added the jakarta-mail-api (email library) dependency provided by Spring Boot's Spring.boot.starter.mail package.

To ensure that the library would be suitable for our needs, I developed a sample program that would send an email to users in the email-spike branch. After thorough testing, I found that the library was working well.

To further evaluate the feasibility of using Spring Boot's mail package, I researched the pros and cons of this approach. My findings are summarized below:

Pros:

-The configuration process is relatively simple, making it developer-friendly.
-No potential security threats have been reported for this package.
-The package is a part of the Spring Boot framework that we are already using to build other parts of our application.

-Supports multiple mail protocols such as SMTP, POP, IMAP, and MIME.

Cons:

-The use of the Mail API may increase the time it takes for code to compile and run, as it can take up a significant amount of heap space allocated for Java.

In total, I spent eight hours on the research spike. Based on my findings, I recommend proceeding with the implementation of the Spring Boot mail package for sending registration confirmation emails to users.

**Total hours spent on Research spike:** 
- 8 hrs
