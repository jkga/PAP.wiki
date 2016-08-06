# Personal Authentication Protocol
Key based Authentication for Servers and Applications

![Temporary logo](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSYOTZKYntkiATw_o3XsopQ_BOO3dmn38PKDN7f-u6LWeiSJ5TztA)


Personal Authentication Protocol (PAP) is a secure authentication protocol for accessing protected
resources in a server including files, directory and accounts. It works by exchanging tokens to generate
unique key that will only work within a session under a limited permission. Server,
applications or any connected nodes must use the same algorithm to validate and generate hashes.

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
Personal Authentication Protocol (PAP) aims to provide secure authentication for sharing protected resources by exchanging unique access key to establish a secured connection with proper permission that will be valid only within a
certain period of time. 


## Overview
PAP works by creating a two way handshake from application to server by exchanging credentials to generate required token used in generating key to access protected resources.This key is stored in the server that must be equivalent against the key from the application. Generating key are both done in server and application which require the same algorithm to succeed.    

Moreover, PAP use standard HTTP request method for sending and receiving resources. Sessions
created in these handshakes could be either read or read/write which prevent the application to
modify a resources without permission. This provides additional security in protecting resources.

![PAP flow](https://lh3.googleusercontent.com/zyi34iD_uKf8v--fEyeZiMM_Edy2R-H3wmyYEWAzfdU6NvY8SXS_ZBgHcyfPnsElZSC6bRU5wIynfc6mKRWAWNaigG3iFI9n9GXi2tsSNXKyJTErUpj6nm0tjSf8SNYqk3gJUY_P114e6q4ERWYgg6NKLOHnLWM63oBbot8TkvOrRPGmB_WY7ZagLlQLFQjEPtb25GMrLxjOSUrCAFsp9KBO_rxnJs9XpiOzOPMhcY3sIuD9VWkkdIKC00DL0JocyXcaW78QuBxt_of7dsrwSlasV7627cKHZd-6UjlaqJM02N2P4ElSu-dGhkert08-elloLnsuXDmYqBtQyB0Emfah1QXqeeizjPia2VyVGcr_nyXAbXPnvPRKoKR21l6tY41N29n9TAHj0RnityCIcEotOhFplK1eMmUAA3RhFr0Cs1D35wIrqyeY6Prco5i1LBDp5S5OZ0IpzvmA5DvjVaG_Z7QfxnmXerkHlr__M-Lj0X5jFnfL_XfZS8o5jQEocFTgaICDAHkQVmw108RmXvYLyMOrHu4Y1yYgMMQFfnrOpNED2PK6648UQWnyFRbrOWBa_GqDUQeCZr6iCFqQPwbs8NCYmK8=w787-h607-no)


PAP is designed to authenticate sub systems securely isolating them from outside connection. It is best suited
for an organization in which closed authentication is required. It may be used for accessing multiple systems by using a single access key issued by the main server allowing it to read or write resources. 

![S2S Authentication](https://lh3.googleusercontent.com/6tKAqX4q_AxT1fW4wqYjvd_97Ui3F9FwaRGsw-IgO37m8EmiwCioyw8444HoqS5oGZijmxFFKNTmByv0nzAZHlXUMuCQW_r1aWJBes5gFQ2MRR5tgPRcl26-KXEbuCc56oVwURjlbf1x6sHaFEtnzrpXXeKtuIoY9Sa-zAkImz6fRXEk-SraLTsQ5IerHo7xr5P3OLxrFRQkYWATBmjBd6L2PQiywffKGIus7Y0UHUdrwUF_7PPHxytLrBlZTBBgxwMal26hPkkXeQeLM3NNxd8fy-Z5IARZ5h78x9k_xWrR07ks-j2gAQi-l8PY6ro6Jza7kme021VNQx_HiDcKMUrC-GKJbPt1VX6iR8_ojEP4prE8Eq2PL_gbvV15R5sNDJOCMNYEPAu4Syy6odlrmhH7UUSF83oQ-mZq7w6CJQIqQGMbHBsZYDG9X2HQfvyGVKjUehrlz7WMYirbKgb3AvzSfpHBBdTq_nQS7X1O4MiaziFhp0eaHLUjhZAIOZyIk30zcKJxPWlF5ZYB0EFc_5XXweUKKOkypLGHiYePb8f55CFbVukxbwnf_YuN6LoLdrpTOetUOfG28L31bXlaxAEpPK--2VM=w791-h469-no)


The figure above shows how X-University authenticate with the UNESCO server requesting a list of
documents about food security. It illustrates how UNESCO server connects and consolidates
resources from other systems using Personal Authentication Protocol preventing them to access directly outside.Please note that this figure is for example only and may not applicable to UNESCO.

