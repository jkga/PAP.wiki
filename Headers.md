## PAP Headers
During the handshake process, a valid PAP headers must be specified to identify what type of request
should be processed by the server and it could be classified by using these HTTP headers as follows:

* **X-PAP-Auth** – Used in authentication handshake of the application to server. This header must
be explicitly set to issue the required token for generating key for accessing protected
resources.

* **X-PAP-Content** – This header must be used in collection handshake to get the requested
resources from the server and should be done using a standard HTTP method such as GET,
POST, PUT and DELETE.

* **X-PAP-Response** - This indicates that header is a response from a PAP server