# Basic Concepts of Domain Fronting
Initially, we developed this tool to determine what domains are frontable programmatically. Despite being unsuccessful in that original vision, it took some research to get to where we are; we felt it pertinent to document our findings. 
## What is Domain Fronting
Domain fronting is a means of circumventing packet inspection by firewall IDS/IPS systems that are using domains as a way to restrict internet traffic. Domain fronting has been used in Command and Control (C2) traffic in attacks by [Active Persistent Threats](https://attack.mitre.org/techniques/T1172/) (APTs) as well as circumvention of censorship with tools such as [Signal](https://signal.org/blog/looking-back-on-the-front/). The idea is to access evil.com, a malicious domain, by accessing allowed.com instead so that traffic can get through the firewall. 
## How Does Domain Fronting Work
Domain Fronting requires that the blocked domain and unblocked domain exist on the same Content Delivery Network (CDN) such as Cloudflare, 
The fundamental method for domain fronting consists of the following:
* Destination domain is an allowed or accepted domain by a blocking entity
* The `Host` header in the HTTP headers is set to the intended, blocked domain
* Due to how HTTPS works, the HTTP section (including HTTP headers) is encrypted with Transport Layer Security (TLS), which stops intermediate routers, firewalls, and other systems that may handle the packet from seeing the intended Host header. 
  * They only see the [Server Name Indication](https://www.cloudflare.com/learning/ssl/what-is-sni/) (SNI) header from the TLS layer. 
* The CDN then receives the packet and [decrypts the TLS layer with the key it has](https://robertheaton.com/2014/03/27/how-does-https-actually-work/), then proceeds to read the `Host` header. 

This graphic from [Ben Dickson at Tech Talks ](https://bdtechtalks.com/2018/06/19/domain-fronting-signal-telegram-censorship/) helps describe this concept well:
![Domain Fronting](https://i2.wp.com/bdtechtalks.com/wp-content/uploads/2018/06/domain-fronting-diagram-618322852-1529437812632.jpg?resize=696%2C438&ssl=1)
## How to Test Domain Fronting
We found that one consistent method of testing domain fronting was reliable enough to use every time. In this, we do what we describe above; however, we have two requirements:
* Target domain must be on CDN
* We know of content, or preferably own content, on the same CDN, which we can use to test the front-ability of the domain. 

The process can be done with tools such as [chkdfront](https://github.com/KINGSABRI/chkdfront) and [fronter](https://github.com/skahwah/fronter) to check if a domain is frontable or not. These tools use the following information:
* You know the CDN the target domain uses.
* You have content to test against which is on the same CDN.

Simpler alternatives the use of a method described by Robin from the blog [https://digi.ninja](https://digi.ninja/), where they describe using the command line tool cURL to [test for front-ability of a cloudfront domain](https://digi.ninja/blog/cloudfront_example.php). This still requires that you know what CDN the domain is using and have or know of content that exists on the same CDN. The method consists of setting the `Host` header to the URL of the blocked domain and the target URI to URL of the unblocked domain. ***Note:*** Make sure the target URL is HTTPS, whether you use this method or any other method as the technique is a consequence of how HTTPS works, as stated above. <br>Looks like this:
```bash
curl -H "Host: d1sdh26o090vk5.cloudfront.net" https://fronted.digi.ninja/
```
*- Source: https://digi.ninja/blog/cloudfront_example.php*
The result of both of these methods is we are looking to see some artifact of a successful connection to your intended resource:
* This could be a 200 OK from the resource.
* This can also be a sub-string or content you check if you should receive if successfully connecting to your intended resource. 

## How to Mitigate Domain Fronting
From an end-user of the CDN and your domain, you cannot mitigate Domain Fronting due to the way the attack works. Unless you intercept the traffic and can decrypt the TLS layer of the packet, you will not be able to detect if Domain Fronting is occurring. The following methods include what an end-user can do to mitigate Domain Fronting:
* Change CDN providers

This means the mitigation will be contingent on how the CDN handles the traffic coming into the endpoints in its network. Since the SNI header in TLS is transmitted in clear-text, this can be compared to the unencrypted `Host` header to see if the traffic is going to where the SNI header intended. This is a showcased mitigation; however, the list of mitigations for CDNs include:
* Compare SNI header to decrypted HTTP `Host` header
  * Also referred to as utilizing HTTPS proxy with SSL termination to identify mismatches between host headers and request URI. 
* CDN resource management
  * The CDN internally tracks SSL certs to the registered resources; however, this is resource-intensive, and not all CDNs implement. 
  * This may also require client approval.

## Resources
- [Domain Fronting in a nutshell](https://www.andreafortuna.org/2018/05/07/domain-fronting-in-a-nutshell/)
- [A 101 on Domain Fronting](https://digi.ninja/blog/domain_fronting.php)
- [Domain Fronting Technique T1172 - MITRE ATT&CK Framework](https://attack.mitre.org/techniques/T1172/)
- [Blocking-resistant Communication Through Domain Fronting](https://www.bamsoftware.com/papers/fronting/)
- [Domain Fronting - Wikipedia](https://en.wikipedia.org/wiki/Domain_fronting)
- [rvrsh3ll/FindFrontableDomains](https://github.com/rvrsh3ll/FindFrontableDomains)
- [Traversing the Kill-Chain - Vincent Yiu](https://gsec.hitb.org/materials/sg2018/D2%20-%20Traversing%20the%20Kill-Chain%20-%20The%20New%20Shiny%20in%202018%20-%20Vincent%20Yiu.pdf)
- [SSL Domain Fronting 101](https://medium.com/rvrsh3ll/ssl-domain-fronting-101-4348d410c56f)
- [What is Domain Fronting](https://bdtechtalks.com/2018/06/19/domain-fronting-signal-telegram-censorship/)
- [What is SNI](https://www.cloudflare.com/learning/ssl/what-is-sni/)
- [How Does HTTPS Work](https://robertheaton.com/2014/03/27/how-does-https-actually-work/)
- [skahwah/fronter](https://github.com/skahwah/fronter)
- [KINGSABRI/chkdfront](https://github.com/KINGSABRI/chkdfront)