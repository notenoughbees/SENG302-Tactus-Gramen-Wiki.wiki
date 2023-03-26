_Research spike log (Library support for team location autocomplete)_
Spike Duration: 6 hrs 

We require third party library support to enable our application to get location data for autocomplete recommendations. Location autocomplete functionality is required in User story #14 - Teams location API and #15 - User Profile Location API. 

The API is accessed by sending an HTTP request with parameters for the location query. The API responds with a JSON of the top 5 matches for the query. 
 
**Proposed package**
- Name: Geoapify
- Version 1.5.1 (current as of 17/03/2023)

**_Pros_**
- Able to access autocomplete functionality without other unneeded functionality
- Developer friendly with example code supplied
- Additional filters can be applied based on user location
- Simple HTTP connection to receive data instead of importing a library 

**Cons**
- API key required for use. Developers will have to sign up and generate a key.


**Total hours spent on Research spike:** 
- 8 hrs
