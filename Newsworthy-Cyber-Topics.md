# Newsworthy Cyber Topics

This wiki-page will serve as a collection of current events in cybersecurity as I learn about them.

## 11 OCT 2023

Source: [Security Now Podcast](https://www.grc.com/sn/SN-943-Notes.pdf)

* Accounts breached at 23andMe - The company claims that 7 million customer records (half of the user base) were affected, by exploiting valid (recycled) login credentials of customers. The presenter of Security now, Steve Gibson, is skeptical whether the threat actors gained access via valid logins and suspects a larger security problem. 

_If 23andMe is to believed, customers using unique (non-recycled), strong passwords should not be affected by the breach._

* [Microsoft Digital Defense Report](https://www.microsoft.com/en-us/security/security-insider/microsoft-digital-defense-report-2023) (MDDR) 2023 - Growth in the frequency of attacks across the industry. Stunning figures:

- of the 78% of IOT devices with known vulnerabilities on customer networks, 46% are not patchable 

_Note: avoid IOT if at all possible when buying appliances_

## 10 OCT 2023

Source: SANS Daily StormCast

* Zip file format - minute in timestamp can exceed 59 minutes because time is not formatted as a string, but 5 bits (can be used to encode the number 63 and thus create invalid time stamp). This results in a parsing error when looking at timestamp through a GUI, the "modified time" appears empty.

_empty "modified time" parameter could be an IoC that threat actors have changed data_ 

* [Sophos Firewall Vulnerability](https://www.sophos.com/en-us/security-advisories/sophos-sa-20231005-exim-vuln) - May lead to remote code execution 

_Fix Available: October 4, 2023: A hotfix for Sophos Firewall was released_ 

## 09 OCT 2023

Source: SANS Daily StormCast

* Github - Secret Scanning Service will now check your repos for any API tokens to see if they are valid tokens for major cloud providers including AWS, Google, Microsoft, and Slack. 

* Android OS in "TV Sticks" have potentially malicious payloads imbedded in them. Difficult from 

_Best to purchase device from reputable vendors, check devices for network traffic communicating with China_

* Curl - library that emulates http requests. On OCT 11, a new version will be published to fix two known vulnerabilities.

_Solution - update unix tools with most recent version of curl_