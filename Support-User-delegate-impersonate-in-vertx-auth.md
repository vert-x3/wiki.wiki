In vert.x API's `User` objects are immutable (not in the sense of internal state, but that a user principal is never expected to change/assume other identity). We do observe that this model is restrictive, and the security landscape is changing to define standard ways of performing operations on behalf of other users.

One of the most recognizable scenarios of an On-Behalf-Of flow is a situation where one user acts for another user. For example, a system administrator takes on a user’s identity to verify an issue reported by the user.

This simple scenario poses several questions to vert.x API:

* what does impersonate mean? (is it temporary or final)?
* what does delegate mean? (is it temporary or final)?
* what are the extra security measures we need to address (OWASP)?

## Current solutions for OBO

### Azure Oauth/OIDC

Microsoft Azure AD implement a new flow to address this scenario: https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-on-behalf-of-flow This new flow is already supported in vert.x auth, however the result of the operation is a new `User` object, which means developers will now have to handle 2 `User` object references across the code as we don't specify any relation between the 2.

### Google Server to Server

Google Oauth2 also defines a new flow to address this scenario: https://developers.google.com/identity/protocols/oauth2/service-account Just like with AD vert.x auth already supports the custom flow, yet again, developers will need to handle the 2 `User` object references across the code.

### Oauth2 Token Exchange

A standardization seems to have been made quite recently to define a vendor neutral way to perform impersonation/delegation in the oauth2 spec. https://tools.ietf.org/html/rfc8693 This flow isn't supported yet in vert.x auth.

## Use case analysis

| Calls     |       |    |
|:--        |:--    |:-- |
| U->SVC    | IMP   | DG |
| SVC->SVC  | IMP   | DG |
| U->U      | IMP   | DG |

```
U: User, SVC: Service; IMP: Impersonate, DG: Delegate
```

* `U -> SVC IMP`: I am logged in as a User in a web application handling support. A user calls in with problem or his/hers account. I would like to impersonate that user to see what he/she sees.
* `U -> SVC -> SVC DG`: I am logged in POB web application. POB need to fetch data from DirMir API. POB uses my token to ask for a new token for DirMir (OBO flow)
* `U -> SVC IMP RBAC`: Logged in reading email. Want to do an Admin task. Adds credentials and gets admin access for a while. (Is this the same as Impersonation?)
* `U -> U DG`: Does this exist? Can a User delegate to another user to do thing as the OBO flow?


