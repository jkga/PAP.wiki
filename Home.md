# Personal Authentication Protocol
Key based Authentication for Servers and Applications

![Temporary logo](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSYOTZKYntkiATw_o3XsopQ_BOO3dmn38PKDN7f-u6LWeiSJ5TztA)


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


## Overview
PAP works by creating a 2 way handshake from application to server by exchanging a token and a key to
access a protected resources. Application must be registered to the server to have a public token to be
used for exchanging another token which is essential in generating a required key for this session. This
key was both computed in server and application using the same algorithm. By default, PAP provides an
algorithm for generating required key. Thus, both nodes must be preconfigured to synchronize and
authenticate against each other. 

Moreover, PAP use standard HTTP request method for sending and receiving resources. Sessions
created in these handshakes could be either read or read/write which prohibits the application to
modify a file without permission. In essence, this provides additional security in writable resources.

![PAP flow](https://lh3.googleusercontent.com/zyi34iD_uKf8v--fEyeZiMM_Edy2R-H3wmyYEWAzfdU6NvY8SXS_ZBgHcyfPnsElZSC6bRU5wIynfc6mKRWAWNaigG3iFI9n9GXi2tsSNXKyJTErUpj6nm0tjSf8SNYqk3gJUY_P114e6q4ERWYgg6NKLOHnLWM63oBbot8TkvOrRPGmB_WY7ZagLlQLFQjEPtb25GMrLxjOSUrCAFsp9KBO_rxnJs9XpiOzOPMhcY3sIuD9VWkkdIKC00DL0JocyXcaW78QuBxt_of7dsrwSlasV7627cKHZd-6UjlaqJM02N2P4ElSu-dGhkert08-elloLnsuXDmYqBtQyB0Emfah1QXqeeizjPia2VyVGcr_nyXAbXPnvPRKoKR21l6tY41N29n9TAHj0RnityCIcEotOhFplK1eMmUAA3RhFr0Cs1D35wIrqyeY6Prco5i1LBDp5S5OZ0IpzvmA5DvjVaG_Z7QfxnmXerkHlr__M-Lj0X5jFnfL_XfZS8o5jQEocFTgaICDAHkQVmw108RmXvYLyMOrHu4Y1yYgMMQFfnrOpNED2PK6648UQWnyFRbrOWBa_GqDUQeCZr6iCFqQPwbs8NCYmK8=w787-h607-no)


PAP is designed to authenticate sub systems securely isolating them from outside connection. It is use
mainly for exchanging resources of associated systems under a limited permission. Thus, it is best suited
for an organization or structure in which closed authentication is required. It may also be used for a
single sign on method attuned with other Authentication protocol. 

![S2S Authentication](https://lh3.googleusercontent.com/6tKAqX4q_AxT1fW4wqYjvd_97Ui3F9FwaRGsw-IgO37m8EmiwCioyw8444HoqS5oGZijmxFFKNTmByv0nzAZHlXUMuCQW_r1aWJBes5gFQ2MRR5tgPRcl26-KXEbuCc56oVwURjlbf1x6sHaFEtnzrpXXeKtuIoY9Sa-zAkImz6fRXEk-SraLTsQ5IerHo7xr5P3OLxrFRQkYWATBmjBd6L2PQiywffKGIus7Y0UHUdrwUF_7PPHxytLrBlZTBBgxwMal26hPkkXeQeLM3NNxd8fy-Z5IARZ5h78x9k_xWrR07ks-j2gAQi-l8PY6ro6Jza7kme021VNQx_HiDcKMUrC-GKJbPt1VX6iR8_ojEP4prE8Eq2PL_gbvV15R5sNDJOCMNYEPAu4Syy6odlrmhH7UUSF83oQ-mZq7w6CJQIqQGMbHBsZYDG9X2HQfvyGVKjUehrlz7WMYirbKgb3AvzSfpHBBdTq_nQS7X1O4MiaziFhp0eaHLUjhZAIOZyIk30zcKJxPWlF5ZYB0EFc_5XXweUKKOkypLGHiYePb8f55CFbVukxbwnf_YuN6LoLdrpTOetUOfG28L31bXlaxAEpPK--2VM=w791-h469-no)


The figure above shows how X-University authenticate with the UNESCO server requesting a list of
documents about food security. It shows the process on how UNESCO server connects and consolidates
resources from other systems using Personal Authentication Protocol separating the private from public
authorization as well.
The systems illustrated in the figure are for example only and may not exist nor associated with
UNESCO.


