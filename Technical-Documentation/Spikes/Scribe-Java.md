

We require an OAuth library which supports OAuth 1.0a for using Garmin's API for creating a user access token when each user connected their Garmin Connect account to our application. The question we are seeking to answer here is what is a suitable library for providing an implementation of the OAuth 1.0a protocol. Upon doing some research, we have decided on using [Scribe Java Version 8.3.3](https://github.com/scribejava/scribejava).

Initially, we looked into using [Spring Security OAuth](https://spring.io/projects/spring-security-oauth), which supports OAuth 1.0. However, the library has reached its end of life and is no longer maintained and supported as it has been replaced with the Spring Security OAuth2.0 library. Documentation for the Spring Security OAuth Library is hard to find and Spring Security OAuth2.0 is not backwards compatible with OAuth 1.0.

Other notable libraries we have considered are:
- [Signpost](https://github.com/mttkay/signpost) (Looks relatively simple to use but is not as popular as Scribe).
- [KOAuth](https://github.com/kovacshuni/koauth) (Less documentation and looks harder to use, implement, and learn)