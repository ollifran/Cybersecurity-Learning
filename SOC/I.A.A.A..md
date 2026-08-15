# I.A.A.A.

## Identification, Authentication, Authorization and Accounting

### Identification and Authentication > Who are you?

The first part is basically about system access. You should show who you are.

`NAME` > Who are you?

`PASSWORD` > Now prove it.

The password can be stolen, and that's why Multifactor Authentication is so important.

#### Multifactor Authentication:
`TOKEN` > Something you have

`SMS` > Something you have

`BIOMETRICS` > Something you are (unique)

### Authorization > What are you allowed to do?

After identification and authentication, the next step is `Authorization`, which gives the user access to specific areas and/or services.

Authorization is the step that verifies whether the user's access matches their profile.

#### Principle of Least Privilege

The user should have the minimum privileges required to perform their tasks.

The principle of least privilege limits unauthorized access and also helps protect data integrity and confidentiality.

### Accounting > What did you do?

Everything you do on a system generates `LOGS`, and these logs record what you did.

##### If a user deletes a single file, `Accounting` will show who did it.

LOG EXAMPLE:

`User > Frank`

`Time > 10:30`

`Action > Delete`

`File > server/database.db`

`Result > SUCCESS`

**All the evidence will be recorded through Accounting. NO LOGS NO CRIME!**
