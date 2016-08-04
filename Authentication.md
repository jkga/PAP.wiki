## Authentication Request
This happens on the first handshake of Application-Server or Server to Server connection using the XPAP-Auth
header using standard HTTP method as stated on PAP Headers section. Requirements are also
needed during the process and must be done on the very first stage to establish a secure session with
both nodes. PAP Auth Handshake including its requirements is shown below. 

![PAP Auth Request](https://lh3.googleusercontent.com/ZtjYqbVu9wu0NsU54FwbEJNffvlnFGCO3l0VCV9GPWCAxc-fgAikHigIDhJ_XxnifRdG6MP0UHjJBCtnsI4Nqck8mhZBQuZEFcZASr6m_CxtDlIWwS4mEtqXQaUik8UdXuGerYOyf1WdskOy9NuycvxxHZ2_m0RizuW8b8TacwDK3aIQOlLzm9fTOkprXdD17M1mUrGYwPThBV96TDgugx_C3L_Fq0DGwS6HrEwV6RJ0rKLF45C7TOxfXzJGxZXAkb38lo1ZvtKqZTPJoz6p1BuognnFQbVie-2Qmqcuk4AG50XPnPTAppjW63K5WvF9edpD9Balt7k_lnpGhzsqGof4Fj2BnOQLBKLSYqsjC6cSCy9AXHzZ5CeFcmYOA7Y2dq54z6DgSGFDpTgo6YrvaLIIl7LOedQnabt6nSomsMqKHCygjbhDHFrYm7eXxhEU_YDOLzcHVRCBXEhPqtD29JS9fMfE6ehT19ZruASMgZm_xTY7g91kVP9zCGIJh9YCSh1bxNuzasJOn9jZpHDio9pM4QhVzMIOpKQoNdJ5Dqr5cKWZciHfyPMDhWE6QLd7tZ2sne1hS16oVFPAnYIkZ9FUWvT-Qzw=w585-h279-no)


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

### MODE

By default, authentication will be set to read-only which allows the system to get the data using POST
request method and GET query parameter. Thus, authenticating without MODE prohibits the application
in modifying or deleting its content and will make the system more resilient to unauthorized access of
the resources. Without this option, an application can create a session to read public data that will be
valid for long period of time or depending upon the system requirements.
To make the session in read/write mode, specify the mode to 444. (Refer to Linux file permission) which
allows an application to use other request method other than POST. As a rule of thumb, sessions in this
mode must be expired within a short period of time nor be re-authenticated even if running in SSL.


**With Mode**

    {app_id:’app_id_value’, token:’public_token’, ’mode’:700}



###### Note: Server and application use JSON as the standard format to exchange data but may also use different format depending upon the system requirements.######






## Authentication Response
Any response coming from the PAP server contains header with X-PAP-Response. It does not indicate if
authentication is successful or an error has been encountered. However, it will respond with a session ID
and a token used to generate a key to access protected resources such as files, account or directory.

![PAP response](https://lh3.googleusercontent.com/n7kSA5lfAA5pKYZVxdz34Va1XfeGlarbYxLZg1Vf1jyjMQj2dqJ9silazpo3f4K8GDc_fAg6WjREEsY0e7EmC_gYY1zDNMnrv85suQTUkIS5aF8ezpaFI_TaFCYQnLEVJniEIr2WWCpDosRzQxKi8HhndGeEiJu9UZHykLfyCMbJq5o5pdP11MVGAU7FIAYebPQPzfM8hV4AENqWbzyZoPSt4TeGBUTpYcevxvrbelE0yoFqa-OYe49nGTeRdVqEgHlHfqiHY7Z292gw3WgNtKCEX5lXcijRtFS3-xIoQj8epFazh2ExEEnvwMHVDEZg6VJymt83R8aLzX4VBsuLldiT2UZ84Q_KHaM9-mAPDogFFn_mz6gdz4PrU730yDV-DKpaxAgLEcm2y7enSH46NiFHgEZnpB8ATvYWgXHtbypFmrXb9j2aoHudi9gWzPcrAtqJr59Ptelcw4UmScY-qvON-jQGr-ZVkyHQf_jMiK3uOSzSS7oylWGMJjCXlSu5x1LBf6x7LK64Je-_d_4RUiXfXi7-GpY6_d8gq5uhgdBOTt9rsXDOu7_gNSoo8fK9hyRqbbQ9jm4XEDJ0ojEiyWkVdWn24dc=w543-h271-no)


### Token
From its name Personal Authentication Protocol, the server and app create custom algorithm to
generate a unique key and unique token to ensure safe authentication that meets application and server
requirements which provides more control to the process. As an example, a unique token could be
created but not limited to sha1 (default) algorithm as illustrated below.

    **TOKEN** = sha1(Public token + microtime());


The algorithm above could generate a unique token using a relative time that may be used on
exchanging key to access resources. However, brute force attack could be used to guess the key needed
to access the data. Here is the revised algorithm to create a better unique token.

    **TOKEN** = sha1(Public token + microtime()+ YOUR_SALT );


By adding a salt to the token, it could be harder to guess as long as the salt used remained private.
Making a good salt mitigate the risk of system breach using pre-computed token. Re hashing it
exponentially also strengthen the generated token.

### Pre-computed Key
From the generated token, a pre-computed key will be calculated to be used as identifier to unlock
resources that must match with the access key from the application along with the session ID generated
by the server. Therefore, this pre-computed key will live within the span of session and will be invalid if
session expires. Generating pre-computed key could be achieved using the same TOKEN and same
hashing algorithm running on both nodes.

    **PRECOMPUTED_KEY**= sha1 (TOKEN + YOUR_SALT);

The pre-computed key must not be included in the response header and must be used only to compare
its value against the actual key from the application.

### SESSION ID
This is a unique connection identifier to allow the application to connect to the server within a period of
time with a specific permission in which tasks it could only perform. This will make sure that authentication key is used once or as needed. It is usually a generated primary key from database as a result of storing the token and pre-computed key along with its expiration. The process were listed below to be more specific on how to generate a session id. 

![PAP Auth Request](https://lh3.googleusercontent.com/ZtjYqbVu9wu0NsU54FwbEJNffvlnFGCO3l0VCV9GPWCAxc-fgAikHigIDhJ_XxnifRdG6MP0UHjJBCtnsI4Nqck8mhZBQuZEFcZASr6m_CxtDlIWwS4mEtqXQaUik8UdXuGerYOyf1WdskOy9NuycvxxHZ2_m0RizuW8b8TacwDK3aIQOlLzm9fTOkprXdD17M1mUrGYwPThBV96TDgugx_C3L_Fq0DGwS6HrEwV6RJ0rKLF45C7TOxfXzJGxZXAkb38lo1ZvtKqZTPJoz6p1BuognnFQbVie-2Qmqcuk4AG50XPnPTAppjW63K5WvF9edpD9Balt7k_lnpGhzsqGof4Fj2BnOQLBKLSYqsjC6cSCy9AXHzZ5CeFcmYOA7Y2dq54z6DgSGFDpTgo6YrvaLIIl7LOedQnabt6nSomsMqKHCygjbhDHFrYm7eXxhEU_YDOLzcHVRCBXEhPqtD29JS9fMfE6ehT19ZruASMgZm_xTY7g91kVP9zCGIJh9YCSh1bxNuzasJOn9jZpHDio9pM4QhVzMIOpKQoNdJ5Dqr5cKWZciHfyPMDhWE6QLd7tZ2sne1hS16oVFPAnYIkZ9FUWvT-Qzw=w585-h279-no)

* GET app’s info having the same app ID and token
* Generate TOKEN using a defined algorithm and salt TOKEN=HASH_ALGORITHM (TOKEN+TIME+SALT);
* Generate pre-computed key using the token above. This token must match against the key from the Application
* STORE the data to the database including the application mode and expiration time (usually how many seconds the session will be valid)
* Get the return session ID from the database.
* Send to application in system defined format <json,xml,txt>


In a session based authorization, an application can create a split session for reading and writing
content by authenticating an app using X-PAP-CONTENT header and specifying appropriate request
method. Please refer to Mode section for more info.

### Resource ID
It contains the user id in which the username and password matched and if authentication includes
Grant option. This must not be included in any regular authentication to avoid confusion with the actual
resources and the requested resource.