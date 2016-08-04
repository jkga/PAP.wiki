This handshake needs the session identification and a token from the server to generate the required
key to access shared and private resources as illustrated on fig 1.x PAP authentication response.

**Generating Access Key**
Using the same scenario on PAP Authentication section, the same algorithm on generating precomputed
key must be utilized to create an exact key to be sent to the server through X-PAP-Content
header. Taken from the example above, Key has been generated using this algorithm:

    KEY= sha1(TOKEN +YOUR_SALT );

######Note: This key has been computed before an application received the token, therefore, it must be computed exactly what the server does to match with the pre-computed key.The salt must be kept private at any cost and should not be routed in a network. Doing so will make your resources at risk and might result to data theft or loss.######


### Filtering incoming resources
To make sure that response that will be received is coming from the real server and has not been
altered or fraud, application can compute the pre-computed token using the same algorithm in
generating pre-computed key. Then, the token along with the resource from the server should match
exactly with the pre-computed token

    PRECOMPUTED_TOKEN= sha1(KEY + YOUR_SALT );


This method allows the application not only to authenticate but also to check the integrity of data it
receive. If it doesn’t match with the token, application could simply ignore the resource received or
immediately close the session.


### Requesting and Receiving resource
Setting the header to X-PAP-Content allows an application to connect through a valid session but still
not allowed to fetch any resources from the server. An appropriate request method listed below
containing a valid session ID, KEY and RESOURCE ID should be utilized. However, POST method must still
be used to fetch data from the server and appending the resource ID in URL is required.

    Example URL. [http://www.example.com?resource_id=125](/#)

Resource ID usually act as unique identifier of resources in the server. It may be a temporary filename
referencing to a temporary account, a phone number etc...


![PAP content](https://lh3.googleusercontent.com/EPqdnw0wW_6zwc2_ah7_vv9xqij80QoWl1sdWq-ZrmXDqsf-reF6uEc8-R4d-ExiKDXeDOKmZlV0yV0TuyEpgA_h0eu-6yBSu_SZrW6rMhAQdK5WZnrWHkrjFAlAafMs-6GjGkZgJmIX2g_7bo8Rx-WS7u1n_QxVXup-YOr8J_YTT6puCEFj8xnYTH1W4JYhVJxFp2XCtZYI2IVkwOD2zFPCJH96GThiFYaf9siF1SM7KHuLC2MS8_PNEK7YXFV0BBhK6PtSIF4h_6OePzXbeROvMl8H5WIpqZbq7jBjLv2UK7ACDTi9aZJI-VJCv0ETErAemkTATtHKWfsZP9SL1Ucj2VUIk7hp75f64UOnOT4S50bcN-ixmHFDykER8kSB-94OVpMekO-5FHC6chZdxXs601BO__GnTjDbRgzl6OyEOjm7_qkd3bUPF44SsyXSMYuR16rtpL0C0_ZzcspXTAn0qwY7b3nFnJM-Fz9sGoyyWre9FqHLa7Ah3S2-YV0Isew8L3bmbhkZ1nCIoN9AoMnGeqdCzOrK_ZbIFO19kUIkYFMFIpgYiCFuzOdv7YrmdoEsALqhwUusIAVCPm2-vX0HTW3f6YE=w543-h525-no)

