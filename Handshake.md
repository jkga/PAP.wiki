## PAP Handshake

Connecting from Server-Server or Server-Application requires only two way handshake in order to fetch
or create a valid resources. These handshakes ensure that the connection is safe from unauthorized
access and allowing it only from authenticated server/s containing valid key or token. Thus, PAP
handshakes may happen on both nodes synchronously. 

![PAP handshake](https://lh3.googleusercontent.com/VdsKp3b1UTK4uJjcED9mRgtfuYLFVlCgUQkDU4m763eXy0ibFlxTxmy8iHCtWt3tDxwx_RE8OIyFIgaluw8I06Td-vkMefeEskV2RnKMhZoHVoSU9qNyDHk8on8m7WErHVOcM4S0DrYCDLot6pnbOdbSgKLdYtxFKC8AyRFEWbnwXrsuHatndb8KsHr6_YnFX6HvLecQ4pgWHH5piixF89U8A6dK1jF7li-TGDtYECI2TUSKefq6v7SkA_gi96QsLnEhSaViQPFgekBiAFB8M4HQSKdNfgS0RD6aW8DA7h3jYVuEynd-p1fcFkFcbQTDD_f4TdIAVBbVbOo1PpjNPp0pMxVAAoQN0ARWd7UWt4C4rRolmtUmbxxNn2mRaee2LW2_A69YnJ2fL0DqKtzuewPmcEdL-lyvMM7RdUFvdQz2UuEIlhS_A6f7fitJTUwfbkRb6dS-fbzj2gAPGWbSXkRvL_4mceUFMY1MJOJPX6oY117EICOG58kvQaI8fNREiszO3Ssjfk2O_ItNvFpvzXXUeOXO0l05ybPkWL9crm210AQS2YsmkluhDHSB-_H7u-J1koFOlalvgMvClE3botBUq19oGR0=w587-h259-no)


**Authentication** process allows the systems to verify the existence of application and reading it’s
configuration on the server and will only generate the required settings which will be used and valid
only within the whole session. This session could not be accessed by any process except the owner of
the session, making it safe from outbound connection. A token and session ID will be issued to the
application if authentication proceeds successfully


Additionally, the generated token issued by the server is unique and cannot be used to retrieve any
resources nor use more than once by application or server. It must be processed with the same way the
server does, which will generate the key for accessing a protected resources that is meant to live within
a short period of time and should not be used in any transaction except those stated above.
After the token has been processed, a **Collection handshake** must be done containing the collection
requirements to access the protected resources residing in the server. Resources may be a user
information, a file or a collection of results coming from server or a third party application.
