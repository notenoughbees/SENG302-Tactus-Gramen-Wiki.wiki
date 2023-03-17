_Research spike log (Library support for team location autocomplete)_
Spike Duration: 6 hrs 

We require third party library support to enable our application to get location data for autocomplete recommendations. Location autocomplete functionality is required in User story #14 - Teams location API and #15 - User Profile Location API. 

"The Address Autocomplete API accepts free-form addresses and address parts as input, and delivers a JSON, GeoJSON, and XML object in response. In addition, you can specify location filters and biases to make the location search more focused."
 
**Proposed package**
- Module-Name: Geoapify
- Version 1.5.1 (current as of 17/03/2023)

**_Pros_**
- Able to access autocomplete functionality without unneeded functionality being imported
- Developer friendly with example code supplied
- Additional filters can be applied based on user location

**Cons**
- API key required for use. Users will have to sign up and generate a key.


**Total hours spent on Research spike:** 
- 3 hrs
