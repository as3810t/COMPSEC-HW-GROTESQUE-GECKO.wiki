This document describes the testing of the Server Endpoints

## Penetration testing

We performed the penetration testing of the server side application by using sqlmap. To use sqlmap we had to collect the list of endpoints, configure sqlmap, and perform the attacks.

The requests made to the server side might contain user defined in three places:
- In the URI as a path variable. An example is the `GET /caff/{id}` URI that gets the data of a CAFF with the user supplied id.
- In the URI as query parameters. GET requests might have query parameters, mainly to configure search criteria, or pagination. An example is the `GET /caff?pageSize=100&offset=0` query that lists all CAFFs paginated.
- In the body of the request. The API receives information in POST and PUT requests with `multipart/form-data` encoding. An example is the `POST /caff` endpoint that creates a CAFF.

Unfortunately, sqlmap does not support `multipart/form-data` requests out-of-the box. However, it is able to process request files, which can contain arbitrary requests. Combining this feature with the feature of defining arbitrary injection points, we were able to generate request files for our endpoints, that mark the possible injection points to the application.

The result of the penetration testing can be seen in the table below. Please note, that these request files contain bearer tokens and id-s, that need to be replaced in a new testing environment!

| Endpoint | Request file | Vulnerable for SQL injection |
| -------- | ------------ | ---------------------------- |
| `POST /auth/login` | [[file\|TestingDocs/requests/authLogin]] | NO |
| `POST /auth/register` | [[file\|TestingDocs/requests/authRegister]] | NO |
| `POST /auth/passwordReset` | [[file\|TestingDocs/requests/authPasswordReset]] | NO |
| `GET /user` | [[file\|TestingDocs/requests/userGetAll]] | NO |
| `POST /user` | [[file\|TestingDocs/requests/userPostOne]] | NO |
| `GET /user/{id}` | [[file\|TestingDocs/requests/userGetOne]] | NO |
| `PUT /user/{id}` | [[file\|TestingDocs/requests/userPutOne]] | NO |
| `DELETE /user/{id}` | [[file\|TestingDocs/requests/userDeleteOne]] | NO |
| `GET /caff` | [[file\|TestingDocs/requests/caffGetAll]] | NO |
| `GET /caff/{id}` | [[file\|TestingDocs/requests/caffGetOne]] | NO |
| `GET /caff/{id}/download` | [[file\|TestingDocs/requests/caffDownloadOne]] | NO |
| `GET /caff/{id}/preview` | [[file\|TestingDocs/requests/caffPreviewOne]] | NO |
| `PUT /caff/{id}` | [[file\|TestingDocs/requests/caffPutOne]] | NO |
| `DELETE /caff/{id}` | [[file\|TestingDocs/requests/caffDeleteOne]] | NO |
| `GET /caff/{id}/comment` | [[file\|TestingDocs/requests/commentGetAll]] | NO |
| `POST /caff/{id}/comment` | [[file\|TestingDocs/requests/commentPostOne]] | NO |
| `GET /caff/{id}/comment/{id}` | [[file\|TestingDocs/requests/commentGetOne]] | NO |
| `PUT /caff/{id}/comment/{id}` | [[file\|TestingDocs/requests/commentPutOne]] | NO |
| `DELETE /caff/{id}/comment/{id}` | [[file\|TestingDocs/requests/commentDeleteOne]] | NO |

As it can be seen, sqlmap did not find any endpoints susceptible to SQL Injection attacks.