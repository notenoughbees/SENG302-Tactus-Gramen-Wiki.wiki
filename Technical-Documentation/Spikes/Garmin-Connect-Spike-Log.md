## Connection?
The purpose of the spike is to answer the question of "How do we retrieve data for a user using Garmin Connect's REST API". In essence, we are required to have the user provide consent for us to access their data in their Garmin Connect account through a series of token exchanges and manual user authentication and authorization.

## Connect Garmin Connect.
To retrieve user information from the Garmin API the user must first allow access for our application to retrieve their data from their Garmin Connect account. This is done using the [OAuth 1.0a specification](https://oauth.net/core/1.0a/). Implementing the steps required by the specification from scratch is quite complex and it is highly recommended that an existing third-party library is used for this process. Thus we have chosen the [Scribe Java](https://github.com/scribejava/scribejava) library for which the [spike log can be found here](/Technical-Documentation/Spikes/Scribe-Java-Spike-Log).

After performing OAuth, the user access tokens and token secrets are useful outputs for us. These are sent with every request for a user's data collected by Garmin Connect. They are essentially user passwords allowing us to access a specific user's data.

The Access token is stored in the database as a `GarminAccessToken` broken down into the two parts, token and secret. However, when making a request to Garmin using [ScribeJava](/Technical-Documentation/Spikes/Scribe-Java-Spike-Log), we must use an OAuth1AccessToken to make the request as outlined in the ["getting started"](https://github.com/scribejava/scribejava/wiki/Getting-Started#step-five-sign-request) documentation. This can be done using the `getAccessToken()` method of a `GarminAccessToken` e.g. `garminAccessToken.getAccessToken()`.
```java
// Example from https://github.com/scribejava/scribejava/wiki/Getting-Started#step-five-sign-request
final OAuthRequest request = new OAuthRequest(Verb.GET, "https://api.twitter.com/1.1/account/verify_credentials.json");
service.signRequest(accessToken, request); // the access token from step 4
final Response response = service.execute(request);
System.out.println(response.getBody());
```