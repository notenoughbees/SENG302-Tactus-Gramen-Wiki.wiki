_Research spike log (Library support for email sending)_
Spike Duration: 8 hrs 

We require third party library support to enable our application to send an email to users to validate their registration.Email sending functionality is required in User story #21 -Confirm Registration E-mail. 

I have created a new email-research spike branch and also I have added the dependency for jakarta-mail-api (email library) provided by spring boot's  Spring.boot.starter.mail package to see if we would be able to use the library for sending registration confirmation emails to the user. Before going forward with the approval of the library, I have added a sample program that would send email to users in the email-spike branch and have found the library to work well. I have also researched through cons and prons of using Spring boot's mail package and my findings are listed below. 

**Proposed package**
- Manifest-Version: 1.0
- Automatic-Module-Name: spring.boot.starter.mail
- Build-Jdk-Spec: 17
- Built-By: Spring
- Implementation-Title: Starter for using Java Mail and Spring Framework's email sending support
- Implementation-Version: 3.0.2
- Spring-Boot-Jar-Type: dependencies-starter

**_Pros_**
- Relatively simple configuration & developer-friendly
- No records of reported potential security threat 
- Part of spring boot framework which we currently are using for building other parts of our application 
- Support for multiple mail protocols (SMTP, POP, IMAP, MIME).

**Cons**
- Code might take longer to compile & run - Mail API may take up a lot of heap space allocated for JAVA 

**Total hours spent on Research spike:** 
- 3 hrs
