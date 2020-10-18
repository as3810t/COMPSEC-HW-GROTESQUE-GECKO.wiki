We documented the behavioral model of our system in this document in the form of sequence diagrams. We created sequence diagrams based on the [[Structural Model of the System]].

**NOTE:** To keep our diagrams simple, we omitted the calls to the database (data stores).

**NOTE:** To keep our diagrams simple, we omitted the calls to the log store. However, it should be assumed that all activity is logged properly.

**NOTE:** To keep our diagrams simple, we omitted the check whether the token the user presents is valid. However, it should be assumed that the *user data manager* performs this check when decodes the token, and if the token is invalid, rejects the request.

## Create user account

The user can create an account by choosing a username, and entering an email address and a password. The request is rejected if:
- The username is already taken
- The email is already used
- The password does not meet the policy

Otherwise the user account is created.

[[DesignDocs/sequence_diagrams/create_user.png]]

## Login

The user can login with either its username or email and the corresponding password. If the password matches the user successfully logs in, and the system generates token that will be expected of the user in subsequent requests in the session.

[[DesignDocs/sequence_diagrams/login.png]]

## User data modification

To modify the user data, the user has to present a token it authorizes itself with, and the modified user data. The user can modify its own data, or an administrator can modify the data of any user. However, the administrators cannot modify the email of users and cannot modify the password of users. Instead, the administrators are allowed to force-reset the password of other users, during which the user receives a temporary password in email which it can use for the next few minutes.

[[DesignDocs/sequence_diagrams/user_data_modification.png]]

## User data query

The get the data of a user, the user has to present a token it authorizes itself with. The user can get the user data, if it tries to get its own data or it is an administrator.

[[DesignDocs/sequence_diagrams/user_data_query.png]]

## Log query

To get the logs, the user has to present a token it authorizes itself with. The user can get the logs, if it is an administrator, as the logs might contain sensitive data.

[[DesignDocs/sequence_diagrams/log_data_query.png]]

## Upload CAFF

To upload a CAFF, the user has to present a token it authorizes itself with. Then the CAFF is validated, and a preview version is generated.

[[DesignDocs/sequence_diagrams/upload_caff.png]]

## Download CAFF

To download a CAFF, the user has to present a token it authorizes itself with. Then the CAFF can be downloaded.

[[DesignDocs/sequence_diagrams/download_caff.png]]

## Search CAFF

To search for a CAFF, the user has to present a token it authorizes itself with. Then the CAFF can be searched for by either the title, or by its associated tags.

[[DesignDocs/sequence_diagrams/search_caff.png]]

## Preview CAFF

To look the preview of a CAFF, the user has to present a token it authorizes itself with. Then the preview can be downloaded.

[[DesignDocs/sequence_diagrams/preview_caff.png]]

## Modify CAFF

To modify a CAFF, the user has to present a token it authorizes itself with. The user can only modify the CAFF, if it is its own, or the user is an administrator. 

[[DesignDocs/sequence_diagrams/modify_caff.png]]

## Delete CAFF

To delete a CAFF, the user has to present a token it authorizes itself with. The user can only delete the CAFF, if it is its own, or the user is an administrator.

[[DesignDocs/sequence_diagrams/delete_caff.png]]

## Comment on CAFF

To comment on a CAFF, the user has to present a token it authorizes itself with. 

[[DesignDocs/sequence_diagrams/make_comment.png]]

## Edit comment

To edit a comment on a CAFF, the user has to present a token it authorizes itself with. The user can only edit its own comment or any comment if it is an administrator.

[[DesignDocs/sequence_diagrams/edit_comment.png]]

## Delete comment

To delete a comment on a CAFF, the user has to present a token it authorizes itself with. The user can only delete its own comment or any comment if it is an administrator.

[[DesignDocs/sequence_diagrams/delete_comment.png]]


