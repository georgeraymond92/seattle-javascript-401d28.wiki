# Oauth
OAuth is a authentication standard that allows you to authorize yourself by using credentials that you may already have on another platform. OAuth uses a series of 'handshakes' to authenticate users and then provides the client with access to the users data they may have on the other platform.
### Order of Operations
* user is prompted to authorize using oAuth
* User is the redirected to a form where they would provide pre existing credentials they may have from providers like google, facebook or GitHub.
* A request is then sent out for a code that is only provided if the credentials are valid
* the code is then returned to the user and the user send the token out to the oAuth providers token server.
* if the Token Server receives a valid code from the user it returns a token
* this token can then be used to authenticate the requests made from the apps server for users information held by the oAuth provider

### Key terms
* code
* token
* JSON Web Token
* Handshake