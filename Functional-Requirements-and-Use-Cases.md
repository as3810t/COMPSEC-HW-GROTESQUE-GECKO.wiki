## Functional requirements

### User management

| ID | Requrirement |
|----|--------------|
| **FU1** | *Users* must be able to register to the service |
| **FU1.1** | *Users* must be able to register to the service with a valid email, globally unique username, and a password. |
| **FU2** | *Users* must be able to login to the service | 
| **FU2.1** | *Users* must be able to login to the service with a valid email or username and the matching password |
| **FU2.1** | *Users* must be able to reset their password with their email address |
| **FU3** | *Users* must be able to modify their profile |
| **FU3.1** | *Users* must be able to modify their username |
| **FU3.2** | *Users* must be able to modify their email |
| **FU3.3** | *Users* must be able to modify their password |
| **FU4** | *Administrators* must be able to list all *users* of the service |
| **FU4.1** | *Administrators* must be able to view the profile of any *user* |
| **FU5** | *Administrators* must be able to modify the profile of any *user* |
| **FU5.1** | *Administrators* must be able to modify the username of any *user* |
| **FU5.2** | *Administrators* must be able to reset the password of any *user* with their email address |
| **FU5.3** | *Administrators* must be able to delete any *user* |

[[RequirementsDocs/use case/Administrator-user management.png]]

[[RequirementsDocs/use case/Users - user management.png]]

### CAFF 

| ID | Requrirement |
|----|--------------|
| **FCa1** | *Users* and *Administrators* must be able to view the list of *CAFF*s  |
| **FCa1.1** | *Users* and *Administrators* must be able to search the list of *CAFF*s |
| **FCa1.1.1** | *Users* and *Administrators* must be able to search for *CAFF*s by their tags |
| **FCa1.1.2** | *Users* and *Administrators* must be able to search for *CAFF*s by their name |
| **FCa2** | *Users* and *Administrators* must be able to view individual *CAFF*s |
| **FCa2.1** | *Users* and *Administrators* must be able to see a preview of the *CAFF*s |
| **FCa3** | *Users* and *Administrators* must be able to upload *CAFF*s |
| **FCa3.1** | *The owner of the CAFF* must be able to modify the *CAFF*'s metadata |
| **FCa3.1.1** | *The owner of the CAFF* must be able to modify the *CAFF*'s name |
| **FCa3.1.2** | *The owner of the CAFF* must be able to modify the *CAFF*'s tags |
| **FCa3.1.3** | *The owner of the CAFF* must be able to delete the *CAFF* |
| **FCa3.1.4** | *Users* that are not *the owner of the CAFF* and not *Administrators* must not be able to modify the *CAFF*s metadata |
| **FCa3.2** | *Administrators* must be able to modify any *CAFF*'s metadata |
| **FCa3.2.1** | *Administrators* must be able to modify any *CAFF*'s name |
| **FCa3.2.2** | *Administrators* must be able to modify any *CAFF*'s tags |
| **FCa3.2.3** | *Administrators* must be able to delete any *CAFF* |
| **FCa4** | *Users* and *Administrators* must be able to download a *CAFF* |

[[RequirementsDocs/use case/Administrator - caff.png]]

[[RequirementsDocs/use case/The owner of the CAFF - caff.png]]

[[RequirementsDocs/use case/User - caff.png]]

### Comments

| ID | Requrirement |
|----|--------------|
| **FCo1** | *Users* must be able to *comment* on *CAFF*s |
| **FCo1.1** | *Users* must be able to edit their *comment*s |
| **FCo1.2** | *Users* must be able to delete their *comment*s |
| **FCo1.3** | *Users* must not be able to edit other *user*s' *comment*s |
| **FCo1.4** | *Users* must not be able to delete other *user*s' *comment*s |
| **FCo2** | *Administrators* must be able to *comment* on *CAFF*s |
| **FCo2.1** | *Administrators* must be able to edit any *comment* |
| **FCo2.2** | *Administrators* must be able to delete any *comment* |

[[RequirementsDocs/use case/Administrator-comment.png]]

[[RequirementsDocs/use case/User - comment.png]]