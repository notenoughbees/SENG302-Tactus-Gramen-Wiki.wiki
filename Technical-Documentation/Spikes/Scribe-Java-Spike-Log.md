The official Garmin documentation states that in order for users to connect their Garmin wearable to our application via Garmin Connect, an OAuth library is required to generate a user access token. The library must support OAuth version 1.0a as the Garmin API does not support versions higher than this. The question we are seeking to answer here is: "What is a suitable library for providing an implementation of the OAuth 1.0a protocol?" Upon doing some research, we have decided on using [ScribeJava Version 8.3.3](https://github.com/scribejava/scribejava).

Initially, we looked into using [Spring Security OAuth](https://spring.io/projects/spring-security-oauth), which supports OAuth 1.0. However, the library has reached its end of life and is no longer maintained and supported as it has been replaced with the Spring Security OAuth2.0 library. Documentation for the Spring Security OAuth Library is hard to find and Spring Security OAuth2.0 is not backwards compatible with OAuth 1.0.

Other notable libraries and alternatives we have considered are:

- [Signpost](https://github.com/mttkay/signpost)
    - Looks simple to use
    - Not as popular as Scribe
- [KOAuth](https://github.com/kovacshuni/koauth)
    - Less documentation
    - Looks harder to use, implement and learn
- Implementing the OAuth 1.0a client protocol from scratch
    - Very complex and not worth the time implementing
    - May require additional libraries for calculating HMAC-SHA1 signature

We have chosen to use ScribeJava because it supports OAuth 1.0a, is advertised as being incredibily simple to understand and set up, and has easy-to-read documentation for exactly how to set it up, with plenty of example code to look at too. We are using the latest version (Version 8.3.3) at the time of writing, because the official documentation advises to always use the latest version.

## Spike branch
[UW1-T181-Spike-connect-garmin-form](https://eng-git.canterbury.ac.nz/seng302-2023/team-600/-/tree/UW1-T181-Spike-connect-garmin-form)

Initially, we created this branch for spiking Garmin API and connecting a user's account to Garmin's API and retrieving data from their Garmin Connect account. However, we quickly realised that this whole process was just OAuth 10.a protocol.

## Setup
Setting up ScribeJava was just a matter of following the ["getting started"](https://github.com/scribejava/scribejava/wiki/Getting-Started) guide and their [Twitter example for OAuth 1.0a](https://github.com/scribejava/scribejava/blob/master/scribejava-apis/src/test/java/com/github/scribejava/apis/examples/TwitterExample.java).

When while setting up the library, the most painful part was trying to set the (optional) call back parameter when getting the authorization URL to redirect the user to during the processing of getting the user to authorize the request token acquired from Garmin.
In theory, we should have been able to set the callback function when using the ServiceBuilder class in order to create a OAuth10aService Object:
```
public OAuth10aService getService() {
    return new ServiceBuilder(GARMIN_KEY)
            .apiSecret(GARMIN_SECRET)
            .callback(callback)
            .build(GarminApi10a.instance());
}
```
However, when using the built service object to get the redirect URL pointing to Garmin's website:
```
service.getAuthorizationUrl(requestToken);
```
The returned URL did not contain the `oauth_callback` parameter and thus after signing in and accepting the permissions on Garmin's website, we were not redirected back to our application.

## OAuth 1.0a Authentication Process
![OAuth 1.0a Authentication](uploads/936de54a89c688f43815d929d9c6f7a3/image.png)

1. Acquire unauthorized request token and token secret. 
    - This requires us to send our consumer key and consumer secret to Garmin. The consumer key and consumer secret are stored in our environment variables on GitLab and in an .env file on our local machines. 
    - The acquired unauthorized request token is stored in plain text in the user's browser's cookies with a 1-hour expiry, HTTP only, secure on, and SameSite Lax. 
    - When a user logs out of the application, the request token is removed from the browser. 
1. User authorizes our acquired request token when they are redirected to the Garmin Connect website by us. 
    - The request token is added to the request parameters of the redirect URL to Garmin Connect. 
1. Acquire the user access token and token secret from Garmin after the user has granted us access. 
    - The token and token secret are encrypted and stored in the database using AES. 
    - The AES key is generated from a secret password and salt which is also stored in environment variables on GitLab and our .env files. 
    - The production password and salt are only stored on Gitlab and not on our local machines, the development password and salt are stored in our .env files and also on GitLab. 
    - The unauthorized request token and token secret are deleted from the browser's cookies (if they have not already expired). 

## Potential security risks
- [NVD](https://nvd.nist.gov/vuln/search/results?form_type=Basic&results_type=overview&query=scribe&search_type=all&isCpeNameSearch=false)
- [Security SNYK](https://security.snyk.io/vuln?search=scribe)
- [Security Database](https://www.mend.io/vulnerability-database/?query=scribe)

Searching for the package "Scribe" and "ScribeJava" on the above security databases, yield little to no results and the few results that do display are not related to the ScribeJava library.

## Licencing
ScribeJava is licenced under a MIT licence, meaning that we are able to use it without limitation or restriction as long as the copyright notice and permission notice remains in the software.