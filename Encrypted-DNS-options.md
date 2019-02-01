
* DNSCurve
* DNSCrypt
* DNSSEC

From https://dnscurve.io/faq/differences-between-dnscurve-and-dnssec.html
```
Differences between DNSCurve and DNSSEC
Differences that favor DNSSEC

DNSSEC can in theory protect DNS data if an attacker compromises the domain's nameservers IF the administrator generates keys and signatures on a separate computer that is not compromised. In practice, domain owners don't do this.
Differences that favor DNSCurve

DNSCurve is encrypted. DNSSEC is not encrypted.
DNSCurve uses Curve25519-based public-key encryption. DNSSEC uses RSA public-key signatures.
DNSCurve has a 128-bit security level. DNSSEC has an 80-bit security level.
DNSCurve requires zero additional packets. DNSSEC requires more than 50% more packets.
DNSCurve requires no new record types. DNSSEC requires DS, DNSKEY, DLV, TLSA, RRSIG, NSEC, NSEC3, NSEC3PARAM.
DNSCurve requires no new registrar interfaces. DNSSEC requires new registrar interfaces for every registrar that supports DNSSEC.
DNSCurve is immune to replay attacks. DNSSEC is vulnerable to replay attacks.
DNSCurve leaks nothing. DNSSEC leaks zone contents through NSEC/NSEC3.
DNSCurve resists network censorship. DNSSEC has no protection against censorship.
DNSCurve increases packet sizes slightly. DNSSEC increases packet sizes significantly.
DNSCurve is not a DDoS source. DNSSEC is a DDoS source.
DNSCurve is safe to use. DNSSEC is a major outage risk.
DNSCurve uses state-of-the-art cryptography. DNSSEC uses obsolete crypto from the 1990s.
DNSCurve is not a PKI. DNSSEC is meant to be a PKI controlled by attackers (world governments).
```

From https://dnscurve.io/faq/
```
10. What's the difference between DNSCurve and DNSCrypt?

With only minor changes, DNSCrypt is basically DNSCurve, brought to secure the link between a client and a resolver. They use the same cryptography and even the same magic string (R6fnvWJ8) in answers. DNSCurve is essentially link-level encrypted DNS via Curve25519XSalsa20Poly1305, and:

DNSCurve is between resolvers and authoritative servers;
DNSCrypt is DNSCurve between clients and resolvers.
```

From https://security.stackexchange.com/questions/91725/dnscrypt-vs-dnscurve
```
With DNSSEC and DNSCurve, one can verify that a DNS response contains what the zone owner configured the authoritative servers to serve. The registrar and the parent zone owner can also produce valid DNSSEC signatures. But no one else can.

In a perfect world, everything would be signed with DNSSEC or DNSCurve, and everybody would run a validating resolver on each device, providing almost end-to-end security.

Unfortunately, this is not the case.

A usual scenario is that the local router has a built-in caching resolver, and all the devices connected to it just use that.

However, the local network is usually the network segment which is the most vulnerable to DNS spoofing. So, it's nice to have DNSSEC/DNSCurve verification on the router, but it doesn't prevent injection of fake DNS responses by someone on the same network as you. This is where DNSCrypt can help.

DNSCrypt is typically deployed using a pair of DNS proxies: a client proxy and a server proxy. The client side of DNSCrypt is a proxy to which regular DNS clients can connect to. It translates regular DNS queries into authenticated DNS queries, forwards them to a server running the server DNSCrypt proxy, verifies the responses, and forwards them to the client if they appear to be genuine. The server side of DNSCrypt receives DNS queries sent by the client proxy, forwards them to a trusted DNS resolver, and signs the responses it receives before forwarding them to the client proxy.

The DNSCrypt server can run on the router, along with a modern DNS resolver. Clients can then run the client code of DNSCrypt, leveraging the router DNS resolver.


    |----- Most vulnerable to attacks ------|            |-- Most vulnerable to censorship --|

         dnscrypt client               dnscrypt server
Laptop/workstation/phone/tablet --------> home router --------> ISP --------> the Internet

    |--------- Secured by DNSCrypt ---------| |------------- Secured by DNSSEC --------------|

Alternatively, companies, organizations and individuals are running public DNS resolvers supporting the DNSCrypt protocol. These can be used as an alternative to running a DNSCrypt server and a DNS resolver on the router. If your ISP is doing DNS-based censorship, this is a way to bypass it (but in that case keep in mind that the 3rd-party DNS resolver you use can still log all your queries).

All you need to use them is a DNSCrypt client such as dnscrypt-proxy or Pcap_DNSProxy. This will make sure that responses you received are the same as what the 3rd party DNS resolver you are using initially sent. However, these responses might not be the correct ones. It's just what these services decided to send to you, not necessarily what the owner of the zone you are querying published.

Some VPN services run their own DNS resolvers, accessible over DNSCrypt, in order to mitigate DNS "leaks". Since you already trust them for tunneling all your traffic, it cannot hurt.

The DNSCrypt client can run on every client device:


    |----- Most vulnerable to attacks ------|            |-- Most vulnerable to censorship --|

         dnscrypt client                                                                                 dnscrypt server
Laptop/workstation/phone/tablet --------> home router --------> ISP ----------> the Internet --------> public DNS resolver

    |----------------------------------- Secured by DNSCrypt -------------------------------------------|
                                                                              |--- Secured by DNSSEC ---|
                                                                     |--- Most vulnerable to logging ---|

Or if you totally trust the local network, the DNSCrypt client can run on the router instead:


    |----- Most vulnerable to attacks ------|            |-- Most vulnerable to censorship --|

                                        dnscrypt client                                                  dnscrypt server
Laptop/workstation/phone/tablet --------> home router --------> ISP ----------> the Internet -------->  public DNS resolver

                                            |------------------ Secured by DNSCrypt --------------------|
                                                                              |--- Secured by DNSSEC ---|
                                                                     |--- Most vulnerable to logging ---|


Finally, you can run your own DNSCrypt server on a remote, trusted network, to get the best possible protection against censorship, while having full control over what the resolver is logging:


    |----- Most vulnerable to attacks ------|            |-- Most vulnerable to censorship --|

        dnscrypt client                                                                                 dnscrypt server
Laptop/workstation/phone/tablet --------> home router --------> ISP ----------> the Internet --------> private DNS resolver

    |----------------------------------- Secured by DNSCrypt -------------------------------------------|

                                                                              |--- Secured by DNSSEC ---|
So, which one do you need?

They are complementary, and address different things.

If you are running your own caching resolvers, having them support DNSSEC and DNSCurve validation is an excellent thing. Unfortunately, as of today, the number of domains signed with DNSCurve is close to zero, and the number of DNSSEC-signed zones is growing pretty slowly.

For all the zones that aren't signed, DNSCrypt cannot protect everything, but it will at least protect the few hops between your client devices and the DNS resolver, which is better than nothing. It also runs on a different port than regular DNS traffic (443 instead of 53), which is enough to bypass some content filters.

But if your primary concern is privacy, what you need is a VPN.
```