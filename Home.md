# Personal Authentication Protocol
Key based Authentication for Servers and Applications

Personal Authentication Protocol (PAP) is a secure authentication protocol for accessing protected
resources in a server including files, directory and accounts. It works by exchanging tokens to generate a
unique key that will only work within a session with a limited permission set on the server. Server,
applications or any connected nodes use the same algorithm to validate and generate hashes.

It is essential for authenticating server-server and application-server which nodes require a strict access
from outbound connection. It is best suitable for personal and enterprise in which closed authentication
is required.

Here are the following benefits in using PAP:
* User defined algorithm
* Session based permission
* Filter invalid incoming resources
* Uses User defined data format
* Uses standard HTTP request method
* Works with other authentication protocol
* Programming Language independent
* Scalable
* Secure


## Objective
Personal Authentication Protocol (PAP) aims to provide secure authentication for sharing protected data
and resources by exchanging unique access key and setting up permission for each session within a
certain period of time. 


## How it works?
PAP works by creating a 2 way handshake from application to server by exchanging a token and a key to
access a protected resources. Application must be registered to the server to have a public token to be
used for exchanging another token which is essential in generating a required key for this session. This
key was both computed in server and application using the same algorithm. By default, PAP provides an
algorithm for generating required key. Thus, both nodes must be preconfigured to synchronize and
authenticate against each other. 

Moreover, PAP use standard HTTP request method for sending and receiving resources. Sessions
created in these handshakes could be either read or read/write which prohibits the application to
modify a file without permission. In essence, this provides additional security in writable resources.

![PAP flow](https://www.dropbox.com/s/etpj2wzw3w9konu/abstract.png?dl=0)
