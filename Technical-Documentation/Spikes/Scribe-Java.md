

We require an OAuth library which supports OAuth 1.0a for using Garmin's API for creating a user access token when each user connected their Garmin Connect account to our application. We have decided on using [Scribe Java Version 8.3.3](https://github.com/scribejava/scribejava).

Initially, we looked into using [Spring Security OAuth](https://spring.io/projects/spring-security-oauth), which supports OAuth 1.0. However, the library has reached its end of life and is no longer maintained and supported as it has been replaced with the Spring Security OAuth2.0 library. Documentation for the Spring Security OAuth Library is hard to find and Spring Security OAuth2.0 is not backwards compatible with OAuth 1.0.

Other notable libraries we have considered are:
- [Signpost](https://github.com/mttkay/signpost)