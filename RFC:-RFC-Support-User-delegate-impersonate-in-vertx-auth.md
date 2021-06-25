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

## Analysis

### U -> SVC IMP

This specific case is quite common, I've double checked how Spring does it. At its simplest, U is logged in. When there's a need to become someone else U1 (say for support), that HTTP request forces a HTTP Redirect to a well known endpoint, which internally, replaces U state, with U1 state and then the request redirects again to the initial call like if only U1 was known to the system.

While this is very simple, I don't think we would need so many redirects dance, but the take-away is that even Spring assumes that impersonation is irreversible (by default), U becomes U1 and if there's a need to become U again, just logout and re-login. (From what I've seen using keycloak UI) this is also a common practice as Admin you can impersonate any user, change their password, but never go back to admin without a logout/login.

### U -> SVC IMP RBAC

We currently have some PR that behaves somehow like this. There is a PR to add a User.merge(User second) method. The idea is to allow merging the attributes and principal objects of a existing user. So U is permissions: [read] but needs to perform some admin task so it loads the Admin user with permissions: `[admin]` and does `u.merge(admin)` which ends up with:

`permisions: [read, admin]`, now the user can perform all operations (and again it's irreversible). This PR is targetting the ChainAuth where for example we can have a chain of (HTTPBasic + 2FA) so the 1st check will create a basic user and the second will enhance it with checks against a second factor auth.

### U -> SVC RBAC

Let's say I have admin permissions but I do not want to have them on my token doing my daily work. (Am I thinking wrong here? Is it OK to have the Admin in Roles, but the API/Application requests a re-authentication when trying to do an admin task?) Is it possible to get an Admin token after re-authenticate and that token expires soon? (I guess this might be an issue if one is not done with all admin task but he token is not valid any more, or should that be handle in the session?)

### U -> U

There is a flow for this too. User-Managed Access (UMA) 2.0: https://justinsecurity.medium.com/uma-2-0-437c293c3283 Where Alice (user) grants permission access to Bob (coach/doctor/whatever) to some specific resources.

## Actions

A set of actions of what needs to be done:

* regardless, when a user `impersonates/delegates` to a different identity, we **MUST** flag that on the user object, so later downstream dependencies (e.g.: `vertx-web`) can pick this flag and for example following OWASP: https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html#renew-the-session-id-after-any-privilege-level-change (Regenerate session ID on any privilege change).
* `vertx-auth-oauth2`: The module requires a single `FLOW` to be set during configuration, it is clear that for many applications this is not how developers will use it and several flows can be used, which requires multiple configuration of the same provider for each flow. The configuration should change from **REQUIRED** to **RECOMMENDED**. Meaning that authentication requests can **OPTIONALLY** specify the desired flow. If the flow is defined in the `authenticate()` method, it takes precedence, if not present, it should pick the one from the provider configuration. If both are missing, then fail the authentication.