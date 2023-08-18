The official Garmin documentation states that in order for users to connect their Garmin wearable to our application via Garmin Connect, an OAuth library is required to generate a user access token. The library must support OAuth version 1.0a as the Garmin API does not support versions higher than this. The question we are seeking to answer here is: "What is a suitable library for providing an implementation of the OAuth 1.0a protocol?" Upon doing some research, we have decided on using [ScribeJava Version 8.3.3](https://github.com/scribejava/scribejava).

Initially, we looked into using [Spring Security OAuth](https://spring.io/projects/spring-security-oauth), which supports OAuth 1.0. However, the library has reached its end of life and is no longer maintained and supported as it has been replaced with the Spring Security OAuth2.0 library. Documentation for the Spring Security OAuth Library is hard to find and Spring Security OAuth2.0 is not backwards compatible with OAuth 1.0.

Other notable libraries we have considered are:

- [Signpost](https://github.com/mttkay/signpost) (Looks relatively simple to use but is not as popular as Scribe)
- [KOAuth](https://github.com/kovacshuni/koauth) (Less documentation and looks harder to use, implement, and learn)

We have chosen to use ScribeJava because it supports OAuth 1.0a, is advertised as being incredibily simple to understand and set up, and has easy-to-read documentation for exactly how to set it up, with plenty of example code to look at too. We are using the latest version (Version 8.3.3) at the time of writing, because the official documentation advises to always use the latest version.