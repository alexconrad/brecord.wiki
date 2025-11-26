The documentation is in openapi 3.1 and it also validates the api requests using [\Bilo\Middleware\OpenApiValidationMiddleware](https://github.com/alexconrad/brecord/blob/main/src/Middleware/OpenApiValidationMiddleware.php)

When any validation fails, the error message from the api is generic `"message": "Validation failed"`, no specifics.

## Assumptions / Observations:
- Without domain context, the assumptions are blind.
- Record time field:
    - i assumed time cannot be in the future.
    - i assumed there is no limit of how old the record can be. However, a warning should be given for X hour(s) old data.
- Notification
    - Specs mention "any previous ones". I assumed this means any current previous ones, as record time is given in the payload and it can be in the past.
- Aggregation Request
    - If "the response should include all matching records", then it's not just aggregation and if there are no filters this can mean a full table scan.
    - This is why i split this in two calls, one that provides all the matching records, and one that provides the aggregated data.

## Over all flow description:
### User create Record via api:
- if the record exists, app returns 422,
- if not, it saves it:
    - into table [records](https://github.com/alexconrad/brecord/blob/main/migrations/003_initial.sql#L98)
    - into table [to_aggregate](https://github.com/alexconrad/brecord/blob/main/migrations/003_initial.sql#L154)
- Publish queue message for notification
- If needed, publish queue message for alert

### Aggregation:
- Record are aggreated by hour, destinationId and reference.
- Cron [src/Command/AggregateCommand.php](https://github.com/alexconrad/brecord/blob/main/src/Command/AggregateCommand.php) runs every minute that aggregates data table from [to_aggregate](https://github.com/alexconrad/brecord/blob/main/migrations/003_initial.sql#L154)
- It uses the RENAME query atomicity so there is no interuption in saving the records.
- It counts and sums positive/negative entries.
- There can be only one instance of this cron running. (used [symfony/lock](https://github.com/alexconrad/brecord/blob/main/composer.json#L21) )

### Search/Aggregation requests
- The api response from [/api/v1/search/request](https://github.com/alexconrad/brecord/blob/main/public/index.php#L31) responds like this:
```json
{
    "id": "1f0ca59a-feec-65a8-a4d1-dad7c3a04e80",
    "status": "QUEUED"
}
```
- The id can be used to check the status of the request.
- Consumer [src/Consumer/AggregateConsumer.php](https://github.com/alexconrad/brecord/blob/main/src/Consumers/SearchRequestConsumer.php) picks up the message and creates a file with the search results
- Upon completion the status of the search id is updated to [DONE](https://github.com/alexconrad/brecord/blob/main/src/Enum/SearchRequestStatus.php#L11)
- Next status request will return:
```json
{
    "id": "1f0ca59a-feec-65a8-a4d1-dad7c3a04e80",
    "status": "DONE",
    "url": "https://host/reports/1f0ca59a-feec-65a8-a4d1-dad7c3a04e80.csv"
}
```
- Same applies to aggregation requests  [/api/v1/search/aggregate](https://github.com/alexconrad/brecord/blob/main/public/index.php#L33), but the file will be json
