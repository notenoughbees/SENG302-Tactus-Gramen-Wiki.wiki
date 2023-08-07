_Research spike log (Library support for Spring Boot Starter Validation)_\
Spike Duration: 3 hrs (6 hrs total due to 2 people working together) 

We would like a new validation process to help speed up our development and have a design for entities/forms that are quick to build upon and understand.
 
**Proposed package**
- Name: Spring Boot Starter Validation
- Version 3.0.2 (current as of 7/08/2023, managed under org.springframework.boot group)

During this spike we researched how to implement the new validation along with doing a small refactor test to see how viable this would be in our product. This test included multi variable dependency validation, single variable validation and class (in our case, a form) validation. All were very easy to work with and understand.

Basic tutorial to get the basics of this package and how it can be used with [thymeleaf](https://spring.io/guides/gs/validating-form-input/).

This library has no security vulnerabilities, as shown in these searches.\
[NVD](https://nvd.nist.gov/vuln/search/results?form_type=Basic&results_type=overview&query=spring-boot-starter-validation&search_type=all&isCpeNameSearch=false)\
[SNYK](https://security.snyk.io/vuln/?search=spring-boot-starter-validation)\
[MEND](https://www.mend.io/vulnerability-database/?query=spring-boot-starter-validation)

**_Pros_**
- Fast development with many predefined validation methods
- Easy customization with custom validation annotations
- Can validate individual fields per annotation or a whole class

**Cons**
- Could not find a way to assign variable for a class when it was invalid.

**Total hours spent on Research spike:**
- 6 hrs
