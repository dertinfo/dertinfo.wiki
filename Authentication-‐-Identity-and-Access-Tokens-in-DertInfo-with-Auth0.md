# Authentication - Identity and Access Tokens with Auth0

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

When a user creates a group the Id of that group creates a new entry into the access token with the id of that group. Indicating that that user is an administrator for that group. Applying that group Id to another user will also allow that your to administer that group. 

In the same way that the Id of the group in the "groupadmin" section indicates that a user can admin the group the same applies for "eventadmin" "venueadmin" and "groupmember" which give different permissions to the user to interact with the API such that the API will only return information appropriate for the level of access and the targeted object (venue, event or group)

If you would like more information about the anatomy of the Access token please raise a documentation issue.


