We want to find out from researching the Garmin API documentation, what data can we get from the API to display on our application?

Garmin's Activity API has a couple endpoints we can use for retrieving the users activities.
We can use the Activity Details Summaries endpoint to get a list of activity details summaries between a specific time range using https://apis.garmin.com/wellness-api/rest/activityDetails, with request parameters of uploadStartTimeInSeconds and uploadEndTimeInSeconds, which are both UTC timestamps.\n
This endpoint returns a JSON array where each activity detail contains a summary and list of samples which has details about the activity at specific point in time.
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

Then each of the samples will also return many parameters 

