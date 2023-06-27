- Spike Duration: Combined effort of 6 hrs (3h each)
- We have found the need to include a third-party library, Chart.js, to implement data visualisation in our application. To implement this, we create a JS file for the chart, and a response body GET method to retrieve the data from the backend. Therefore, we pass data from the server and handle visualisation on the client-side. The dependency is implemented through gradle integration with the latest webjar obtained from https://mvnrepository.com/artifact/org.webjars/chartjs. 
- Proposed package
	- Name: Chart.js
	- Version 4.1.2
- Pros
	- Large community that maintains this open source library and thorough			documentation.
	- Library has plenty of extensions to handle custom graph types.
	- MIT License gives us free access to use and modify the library.
	- Easy interface for us to develop on.
- Cons
	- May require some onboarding time for team members who are not familiar with the library. 
	- Does not have direct integration with Spring MVC or Thymeleaf, however it is still straightforward to implement as a separate JS file and utilising GET requests.

- Total hours spent on Research spike:
	6 hrs
- Security Vulnerabilities
1. https://security.snyk.io/vuln?search=Chart.js
2. https://nvd.nist.gov/vuln/search/results?form_type=Basic&results_type=overview&query=Chart.js&search_type=all&isCpeNameSearch=false
3. https://www.mend.io/vulnerability-database/?query=Chart.js

- Minimum viable product [commit](https://eng-git.canterbury.ac.nz/seng302-2023/team-600/-/commit/cdbab2d66e6cd6edac7338509676d26e59510a88)

![image](uploads/a4e0cef5ca114b550f622b1fcd3ee934/image.png)