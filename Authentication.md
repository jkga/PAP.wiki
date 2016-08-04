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