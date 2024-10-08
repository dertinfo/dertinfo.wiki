This wiki page describes how we authenticate users for actions within the client application and the API. We use access tokens and identity token issued from Auth0 in order to authenticate a user to access certain areas of the "Website" of "App" when a user logs in they are presented the Auth0 login screen (aka Auth0 Lock) which allows the user to login (or signup)

![image](https://github.com/user-attachments/assets/5a606dd8-dd1b-4d22-a934-beff391d93d6)

A user enters their username and password and is then authenticated against the information stored at Auth0. Dertinfo has no knowledge of a users password which helps us reduce the risk to our users of password reuse. 

When the user has logged in they we set an identity token and access token and these are stored in localStorage in the browser along with some information about the token expiry. 

![image](https://github.com/user-attachments/assets/3895baef-6196-4ea6-b561-09b1d132cd9f)

Information stored in the identity token allows us to present information to the user that we hold of them such as the email address and contact information. 

Information stored in the access token is to inform the API what the user has permission for. 

## Token Anatomy

It is possible to view the contents of an Id Token or access token by passing the Id token or the access token to the online tool [https://jwt.io](https://jwt.io) which will unpack the token and show you it's contents. 

It is important to note that any information that you pass to a user in the browser should be specific for the logged in user and should be relatively harmless in the event of cross site scripting or other such that masses of data cannot be gained from some sort of token hack. Ideally in the event of any breach the information gained should have a limited the blast radius such that minimal harm can be caused.

Here is an example of a payload that we store in an identity token

```
{
  "https://dertinfo.co.uk/gdprconsentgained": true,
  "https://dertinfo.co.uk/superadmin": false,
  "https://dertinfo.co.uk/dodadmin": true,
  "nickname": "example",
  "name": "example@example.com",
  "picture": "https://s.gravatar.com/avatar/bd41b93d63401a3ce44e2a5e2daeed4a?s=480&r=pg&d=https%3A%2F%2Fcdn.auth0.com%2Favatars%2Fda.png",
  "updated_at": "2024-10-08T12:15:29.241Z",
  "email": "example@example.com",
  "email_verified": true,
  "iss": "https://dertinfodev.eu.auth0.com/",
  "aud": "JREkJwdUbZmUs7d983uBXnrZu9UOWbd9",
  "iat": 1728389729,
  "exp": 1728425729,
  "sub": "auth0|603b7717feee0b0069b3f3e9",
  "at_hash": "2RFQXQQsjCvI9RkJxfAZtQ",
  "sid": "65QZeBamSaiweVZCzjE4hjgCI1j8G7kx",
  "nonce": "_vynwrOQIs30hFLw6qg1gOTgvgsdd0qq"
}
```
Not that these values only affect the client and where we have settings such as "superadmin" these only affect visual elements in the client and give no access to data as this is all controlled at the API of which these values have no effect on. 

If you would like more information about the anatomy of the Id token please raise a documentation issue.

Here is and example of a payload that we store in an access token

```
{
  "https://dertinfo.co.uk/superadmin": false,
  "https://dertinfo.co.uk/dodadmin": false,
  "https://dertinfo.co.uk/groupadmin": [
    "10",
  ],
  "https://dertinfo.co.uk/eventadmin": [
    "2"
  ],
  "https://dertinfo.co.uk/venueadmin": [],
  "https://dertinfo.co.uk/groupmember": [],
  "iss": "https://dertinfo.eu.auth0.com/",
  "sub": "auth0|603d...8245",
  "aud": [
    "api.dertinfo.co.uk",
    "https://dertinfo.eu.auth0.com/userinfo"
  ],
  "iat": 1728390916,
  "exp": 1728398116,
  "scope": "openid profile email offline_access",
  "azp": "yxGX....dChH"
}
```

These values are what are sent to the API but cannot be adjusted or edited in order that the API can trust that what is described in this token has been issued by the auth provider with no edits. This allows the API to present information to the client that the client is allowed to access. 

When a user creates a group the Id of that group creates a new entry into the access token with the id of that group. Indicating that that user is an administrator for that group. Applying that group Id to another user will also allow that your to administer that group. This information is stored in Auth0 against the user in order to keep track of access. The user has no ability to adit this attached data and is stored in a field called "App MetaData"

![image](https://github.com/user-attachments/assets/8d773aeb-9989-4690-88c3-b6f4dfb24d0c)

In the same way that the Id of the group in the "groupadmin" section indicates that a user can admin the group the same applies for "eventadmin" "venueadmin" and "groupmember" which give different permissions to the user to interact with the API such that the API will only return information appropriate for the level of access and the targeted object (venue, event or group)

If you would like more information about the anatomy of the Access token please raise a documentation issue.

## Auth0 Actions

When a user logs in there is some default information in the Auth token and the Id token in order to manage the lifetime of the token. To add other information to the token we need to use Auth0 actions (formally rules EOL 18 November 2024) to augment the tokens with the information that we want access to. 

To do this when a user logs in we execute an action similar to the below to build the tokens so that they contain the information that we want to present for the client and the API. 

```
/**
* Handler that will be called during the execution of a PostLogin flow.
*
* @param {Event} event - Details about the user and the context in which they are logging in.
* @param {PostLoginAPI} api - Interface whose methods can be used to change the behavior of the login.
*/
exports.onExecutePostLogin = async (event, api) => {

  var customNamespace = 'https://dertinfo.co.uk';
  if (api.idToken && event.user.user_metadata) {
    api.idToken.setCustomClaim(`${customNamespace}/firstname`, event.user.app_metadata.firstname);
    api.idToken.setCustomClaim(`${customNamespace}/lastname`, event.user.app_metadata.lastname);
  }
  if (api.idToken && event.user.app_metadata) {
    api.idToken.setCustomClaim(`${customNamespace}/gdprconsentgained`, event.user.app_metadata.gdprConsentGained);
    api.idToken.setCustomClaim(`${customNamespace}/superadmin`, event.user.app_metadata.isSuperAdmin);
    api.idToken.setCustomClaim(`${customNamespace}/dodadmin`, event.user.app_metadata.isDodAdmin);
  }
  if (api.accessToken && event.user.app_metadata) {
    api.accessToken.setCustomClaim(`${customNamespace}/superadmin`, event.user.app_metadata.isSuperAdmin);
    api.accessToken.setCustomClaim(`${customNamespace}/dodadmin`, event.user.app_metadata.isDodAdmin);
    api.accessToken.setCustomClaim(`${customNamespace}/groupadmin`, event.user.app_metadata.groupadmin);
    api.accessToken.setCustomClaim(`${customNamespace}/eventadmin`, event.user.app_metadata.eventadmin);
    api.accessToken.setCustomClaim(`${customNamespace}/venueadmin`, event.user.app_metadata.venueadmin);
    api.accessToken.setCustomClaim(`${customNamespace}/groupmember`, event.user.app_metadata.groupmember);
  }

  if (event.user.app_metadata.condition === "success") {
    // This Action succeeded, proceed with next Action.
    return;
  }

  if (event.user.app_metadata.condition === "failure") {
    // This Action failed, stop the login with an error response.
    return api.access.deny("Failure message");
  }
};

```
In this way we augment the token with inforamtion that we want to storage at auth0 

## Updating information at Auth0

As stated above when a user creates a new group then we update Auth0 with that group Id for that User. We do this via a call to the API to create the group which in turn uses a Auth0ManagementApiClientSecret in order to make a call to Auth0 to update the user and assign the created group Id to that user. This Auth0ManagementApiClientSecret is secret and should only ever be exposed to a confidential client (The API) as it has the ability to update any user in the authentication tenant.

## Auth0 Tenants

We have a separate tenant for each of out deployment environments of production. staging and development. This is important in order to ensure that we do not get cross contamination of access from one tenant to another (e.g groupadmin for group 4 in dev cannot access group 4 in production). It also allows us to test authentication updates when making changes to the auth system. 
