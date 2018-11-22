# Basic Access Authorization

Basic Access Authorization is a method by which an application can send a username and password with the headers of an HTTP request.

  - username and password are hashed, but not encrypted
  - should only be used in conjunction with HTTPS because of this


## Client-side encoding

  - The username and password are combined with a single `:` without spaces.
  - The resulting string is encoded into an octet sequence, usually UTF-8, although it is by default unspecified
  - The resulting string is then base64 encoded
  - It is then attached to the authorization field along with the authorization type
 
`Authorization: Basic QWxhZGRpbjpPcGVuU2VzYW1l`