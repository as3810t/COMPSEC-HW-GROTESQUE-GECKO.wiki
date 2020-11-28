This document documents the testing of the server side application.

## Penetration testing

We performed the penetration testing of the server side application by using sqlmap. To use sqlmap we had to collect the list of endpoints, configure sqlmap, and perform the attacks.

The requests made to the server side might contain user defined in three places:
- In the URI as a path variable. An example is the `GET /caff/{id}` URI that gets the data of a CAFF with the user supplied id.
- In the URI as query parameters. GET requests might have query parameters, mainly to configure search criteria, or pagination. An example is the `GET /caff?pageSize=100&offset=0` query that lists all CAFFs paginated.
- In the body of the request. The API receives information in POST and PUT requests with `multipart/form-data` encoding. An example is the `POST /caff` endpoint that creates a CAFF.

Unfortunately, sqlmap does not support `multipart/form-data` requests out-of-the box. However, it is able to process request files, which can contain arbitrary requests. Combining this feature with the feature of defining arbitrary injection points, we were able to generate request files for our endpoints.

The result of the penetration testing can be seen in the table below:

| Endpoint | Request file | Vulnerable for SQL injection |
| -------- | ------------ | ---------------------------- |
| `/auth/login` | [[file|TestingDocs/requests/authLogin]] | NO |
| `/auth/register` | [[file|TestingDocs/requests/authRegister]] | NO |
| `/auth/passwordReset` | [[file|TestingDocs/requests/authPasswordReset]] | NO |