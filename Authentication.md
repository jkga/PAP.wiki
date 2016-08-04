## Authentication Request
This happens on the first handshake of Application-Server or Server to Server connection using the XPAP-Auth
header using standard HTTP method as stated on PAP Headers section. Requirements are also
needed during the process and must be done on the very first stage to establish a secure session with
both nodes. PAP Auth Handshake including its requirements is shown below. 




Server may supply X-PAP-Auth value with application name or any preferred value which describes
where the authentication comes from. Optionally, it may be supplied with the word value “Grant” which
means authorization involves granting permission using username and password. Using Grant option
without username and password requirement will result in authentication failure. Here is the sample of
proper requirements in JSON format issued by the application:

**Without Grant Option**

    {app_id:’app_id_value’, token:’public_token’}

**With Grant Option**

    {app_id:’app_id_value’, token:’public_token’, username:’your_username’, password: ‘your_password’}

Application must not use MODE using grant option because session must be created in read-only mode
in which Grant was created solely to authorize and not to modify any resources. Application may send
authorization request with mode requirement by appending ‘mode’ with its value on the requirements.

**With Mode**

    {app_id:’app_id_value’, token:’public_token’, ’mode’:700}


### MODE

By default, authentication will be set to read-only which allows the system to get the data using POST
request method and GET query parameter. Thus, authenticating without MODE prohibits the application
in modifying or deleting its content and will make the system more resilient to unauthorized access of
the resources. Without this option, an application can create a session to read public data that will be
valid for long period of time or depending upon the system requirements.
To make the session in read/write mode, specify the mode to 444. (Refer to Linux file permission) which
allows an application to use other request method other than POST. As a rule of thumb, sessions in this
mode must be expired within a short period of time nor be re-authenticated even if running in SSL.


###### Note: Server and application use JSON as the standard format to exchange data but may also use different format depending upon the system requirements.######