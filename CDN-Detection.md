# CDN Detection
In this section of the wiki, we discuss:
* What a CDN is.
* How our tool detects a CDN a domain uses.

## What Is a CDN
A Content Distribution Network (CDN), sometimes also called a Content Delivery Network, is a set of servers over different geographical areas which provide desired content in a fast manner. The "fast-ness" comes from many servers with the ability to cache and provide content for the requesting client as the server may be closer to the client than the actual requested resource. 

## Methods For Detecting CDNs
When requesting for a specific resource or domain which uses a CDN, you will always first contact the CDN endpoint before accessing the desired resource. Due to this, we can use a few techniques to accurately fingerprint the domain for the CDN it uses.

### CNAME Based
A Canonical Name Record (CNAME RECORD) is a type of record in Domain Name Servers (DNS servers) which will relate a domain to another. This is a common artifact to see when a domain uses a CNAME record. We see the domain name become linked to the CDN which then directs to the resource. This can be checked using the `host` command in your Unix operating system:
```bash
host -t cname domain.com
```
This will return any CNAME records which exist with that domain. For example, a cloudflare domain called domain.com has the following CNAME:
```
www.domain.com is an alias for www.domain.com.cdn.cloudflare.net.
```
From this found record, we then can sub-string search using our list of CDN URIs. This one would be `.cloudflare.net`. 

### WHOIS Based
WHOIS uses the IANA database for registered IP addresses and domains to grab information about a given IP address and domain. For using with regard to a CDN, we want to make sure we run the WHOIS on the IP address that a given resource or domain is resolving to. If the resource is using a CDN, the IP address will be to one of the many endpoints a CDN would have. Therefore, if we run a WHOIS lookup on the IP address, the information returned is with regard to the CDN provider that registered the IP address for that node. From here we can analyze different headers within the response and fingerprint the type of CDN being used. The following command would be used to find Cloudflare domains:
```
$ whois 104.16.50.14 | grep "cloudflare\|CLOUDFLARE"
NetName:        CLOUDFLARENET
Comment:        All Cloudflare abuse reporting can be done via https://www.cloudflare.com/abuse
OrgNOCEmail:  noc@cloudflare.com
OrgTechEmail:  rir@cloudflare.com
OrgAbuseEmail:  abuse@cloudflare.com
RAbuseEmail:  abuse@cloudflare.com
RNOCEmail:  noc@cloudflare.com
RTechEmail:  rir@cloudflare.com
```

### Server header Based
Another method is to directly request the resource or data from the URI/URL and analyze the headers of the response. This can reveal any intermediate caching or servers used in tandem with the content received. </br> 
Headers we use in the tool are:
* server
* via

These will show us any server data or extraneous data which the server response with allowing us to sub-string search for any of the CDN URIs. 
