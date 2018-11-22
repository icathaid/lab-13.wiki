# Basic Access Authorization

Basic Access Authorization is a method by which an application can send a username and password with the headers of an HTTP request.

  - username and password are hashed, but not encrypted
  - should only be used in conjunction with HTTPS because of this


### Client-side encoding

  - The username and password are combined with a single `:` without spaces.
  - The resulting string is encoded into an octet sequence, usually UTF-8, although it is by default unspecified
  - The resulting string is then base64 encoded
  - It is then attached to the authorization field along with the authorization type
 
`Authorization: Basic QWxhZGRpbjpPcGVuU2VzYW1l`

# JSON Web Tokens:
   -   Allows the sending of credentials stored as a JSON web object
   -   JWTs can be digitally signed to verify authenticity.
   -   Typically, after logging in, the user will be returned a JWT containing an authorization token that can be included with the headers of subsequent requests to access protected routes without having to sign in over and over again.

## Structure:

#### Header:
-   contains type of token (JWT) and type of hashing algorithm used   
#### Payload:
-   contains claims
-   payload is then base64 encoded
#### Signature:
-   The signature is created by taking the encoded header and payload, a secret, and the hashing algorithm specified in the header, and sign that.  This will ensure that none of the data was changed along the way.
