We want to find out from researching the Garmin API documentation, what data can we get from the API to display on our application?

Garmin's Activity API has endpoints we can use for retrieving the users activities.
We can use the Activity Details Summaries endpoint to get a list of activity details summaries between a specific time range using https://apis.garmin.com/wellness-api/rest/activityDetails, with request parameters of uploadStartTimeInSeconds and uploadEndTimeInSeconds, which are both UTC timestamps.

This endpoint returns a JSON array where each activity detail contains a summary and list of samples. Each sample contains details about the activity at a specific point in time.
The returned activity summary field may contain many parameters but the key fields for us would be:
- summaryId (string) - identifier for the summary
- activityId (string) - identifier for the activity at Garmin Connect
- startTimeInSeconds (integer) - as UTC timestamp
- activityType (string)
- averageHearRateInBeatsPerMinute (integer)
- averageSpeedInMetersPerSecond (float)
- activeKilocalories (float)
- distanceInMeters (float)
- maxHeartRateInBeatsPerMinute (float)
- maxSpeedInMetersPerSecond (float)
- steps (integer)
- isParent (boolean) - activities can have parent or child activities and if this field is present it will tell us if this activity is a parent activity, a parent activity for example is an activity type of MULTI_SPORT
- parentSummaryId (string) - will be present if isParent is true

Then each of the samples may also return many parameters but some of the following would be the important fields for us:
- startTimeInSeconds (integer) - start time of the sample as UTC timestamp
- hearRate (integer) - in beats per minute
- speedMetersPerSecond (float) - this field is not supported for pool swimming activities
- stepsPerMinute (float)
- totalDistanceInMeters (float)
- powerInWatts (float) - this field can be used for the calories graph task in UW3 by converting the power into calories

If the Activity API endpoint is not useful or available then an alternative endpoint we could use is the Epoch summary endpoint with https://apis.garmin.com/wellness-api/rest/epochs. This takes request parameters uploadStartTimeInSeconds and uploadEndTimeInSeconds to specify a time range to find the summary.

This endpoint could be used if there is insufficient data to create any of the graphs for the activity, although this endpoint does not include any heart rate information.

The response is a JSON array of wellness monitoring summaries. A wellness monitoring summary may contain many parameters but the ones important to us would be:
- summaryId (string)
- startTimeInSeconds (integer)
- activityType (string)
- durationInSeconds (integer)
- steps (integer
- distanceInMeters (float)
- activeKilocalories (integer)