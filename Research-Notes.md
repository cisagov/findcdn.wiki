This page is dedicated to notes and findings during research which we would like to note for anyone who is using or looking to use this tool.
## Using ESNI to Front Domains
As we have stated in our [Domain Fronting](https://github.com/Pascal-0x90/dyFront/wiki/Domain-Fronting) page, Domain Fronting can be accomplished by:
* Change the HTTP `Host` header to the restricted domain and using HTTPS
  * The `Host` header in HTTP will be encrypted.
  * HTTPS prevents intermediate routers and firewalls from blocking the request.
* We set the URI or intended domain URL to the resource which the firewall will allow us to access.
  * This allowed URI needs to be on the same Content Delivery Network (CDN) as our blocked domain.
* When sending the request, the intermediate firewalls allow the request.
* The CDN receives the request, decrypts the HTTP header, then will redirect based on the HTTP `Host` header. 

We also mentioned in the mitigation section, a CDN can implement comparisons between the decrypted `Host` header and the clear-text (unencrypted) SNI header from the TLS layer. This is what services such as CloudFront and CloudFlare have implemented. This makes it hard to successfully send a fronted domain without getting the dreadful `421 Misdirected Request` error code. Thankfully, Cloudflare has implemented Encrypted SNI (ESNI). ESNI allows for everything to be sent encrypted from the HTTP headers to the TLS headers. This is as a result of the rise of privacy concerns and to protect the users of said services. <br><br>
This being said, ESNI can be used to front domains. If we encrypt the SNI header, Cloudflare will not read what is inside of the header and will not compare the HTTP `Host` header to the SNI header. This then allows us to successfully front a domain hosted on Cloudflare. The downside here is we can only do it successfully with Cloudflare and not with other services such as CloudFront or GoogleCDN which is why we chose not to use this as the method for detecting fronta-bility. <br><br>
More on this concept can be found here on Robins blog: [Domain fronting through Cloudflare](https://digi.ninja/blog/cloudflare_example.php)
## Not All Cloudfront Domains Are "Unfront-able"
As of [April 2018](https://en.wikipedia.org/wiki/Domain_fronting) Cloudfront, an Amazon service, has limited the ability to use Domain Fronting through their service. The implementation of this protection and mitigation works on all domains hosted on different AWS accounts.
As stated by CloudFront "[i]f the two AWS accounts do not match, CloudFront
    will respond with a '421 Misdirected Request' response to give the client a
    chance to connect using the correct domain."
  - More information technical information from CloudFront on the changes done
    [here](https://aws.amazon.com/blogs/networking-and-content-delivery/continually-enhancing-domain-security-on-amazon-cloudfront/).