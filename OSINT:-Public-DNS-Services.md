### Abrev
DNS-over-HTTPS/3 == DoH
DNS-over-TLS/DoQ == DoQ
### Google Public DNS
[Source](https://developers.google.com/speed/public-dns/docs/using)
[DNS-over-HTTPS (DoH)](https://developers.google.com/speed/public-dns/docs/doh)
[DNS-over-TLS](https://developers.google.com/speed/public-dns/docs/dns-over-tls)
8.8.8.8 dns.google
8.8.4.4 dns.google
2001:4860:4860::8888 dns.google
2001:4860:4860::8844 dns.google
### CloudFlare 1.1.1.1
[Source](https://one.one.one.one/)
1.1.1.1 one.one.one.one
1.0.0.1 one.one.one.one
### OpenDNS
[Source](https://www.opendns.com/setupguide/?url=familyshield)
[DNS-over-HTTPS (DoH)](https://support.opendns.com/hc/en-us/articles/360038086532-Using-DNS-over-HTTPS-DoH-with-OpenDNS)
#### Standard DNS
208.67.222.222 resolver1.opendns.com
208.67.220.220 resolver2.opendns.com
2620:119:35::35 dns.umbrella.com
2620:119:53::53 dns.umbrella.com
#### FamilyShield
208.67.222.123 familyshield.opendns.com
208.67.220.123 familyshield.opendns.com
2620:119:35::123 familyshield.opendns.com
2620:119:53::123 familyshield.opendns.com
### Control-D (WindScribe Sister Company)
[Source](https://controld.com/free-dns)
#### Unfiltered
76.76.2.0
76.76.10.0
2606:1a40::
2606:1a40:1::
DoH: https://freedns.controld.com/p0
DoQ: p0.freedns.controld.com
#### Filter: Malware 
76.76.2.1
76.76.10.1
2606:1a40::1
2606:1a40:1::1
DoH: https://freedns.controld.com/p1
DoQ: p1.freedns.controld.com
#### Filter: Ads and Tracking (Malware + Ads and Tracking)
76.76.2.2
76.76.10.2
2606:1a40::2
2606:1a40:1::2
DoH: https://freedns.controld.com/p2
DoQ: p2.freedns.controld.com
#### Filter: Social (malware + Ads and Tracking + Social Networks)
76.76.2.3
76.76.10.3
2606:1a40::3
2606:1a40:1::3
DoH: https://freedns.controld.com/p3
DoQ: p3.freedns.controld.com
#### Family Friendly (Malware + Ads and Tracking + Adult Content and Drugs)
76.76.2.4
76.76.10.4
2606:1a40::4
2606:1a40:1::4
DoH: https://freedns.controld.com/family
DoQ: family.freedns.controld.com
#### Uncensored (Censored Domains from various countries)
76.76.2.5
76.76.10.5
2606:1a40::5
2606:1a40:1::5
DoH: https://freedns.controld.com/uncensored
DoQ: uncensored.freedns.controld.com
### DNS Resources
Gibson Research Corporation Doman Name Speed Benchmark [Tool](https://www.grc.com/dns/benchmark.htm)
[PublicDNS.xyz](https://www.publicdns.xyz/)
[DNSLookup.Online](https://dnslookup.online/)