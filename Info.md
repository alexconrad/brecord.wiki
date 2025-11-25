The documentation is in openapi 3.1 and it also validates the api requests using [\Bilo\Middleware\OpenApiValidationMiddleware](https://github.com/alexconrad/brecord/blob/main/src/Middleware/OpenApiValidationMiddleware.php)
When any validation fails, the error message from the api is generic `"message": "Validation failed"`, no specifics.
It can be viewed at https://bilo.tamisoft.ro/docs.html
It also documents the webhooks.
