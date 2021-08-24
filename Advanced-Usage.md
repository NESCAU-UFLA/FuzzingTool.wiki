**Note**: If you installed the app via pip, just replace the `./FuzzingTool.py` to `FuzzingTool`

# Plugin scanners
## Reflected
The reflected scanner checks if the payload was reflected on the response body.
```
--scanner Reflected
```
Example:
```
./FuzzingTool.py -u https://domainexample.com/?search=$ -w ~/wordlists/xss.txt --scanner Reflected
```

## Find
The find scanner searches for a match REGEX on response body.
```
--scanner Find=REGEX
```
Example:
```
./FuzzingTool.py -u https://domainexample.com/?id=$ -w ~/wordlists/sqli.txt --scanner Find='SQL Syntax'
```

## Grep
Grep content based on a regex match into the response body.
```
--scanner Grep=REGEX[;REGEX]*
```
Example: Grep emails during the path discovery. Only accept the result if grep an email.
```
./FuzzingTool.py -u https://domainexample.com/$ -w 'Robots;~/wordlists/paths.txt' --scanner Grep=email
```

# Plugin wordlists
## CrtSh
The crtsh build the wordlist for SubdomainFuzzing purposes, based on the content of https://crt.sh/.
```
-w CrtSh=TARGET_HOST
```
Examples:
```
./FuzzingTool.py -u https://$.domainexample.com/ -w CrtSh
./FuzzingTool.py -u https://$.domainexample.com/ -w CrtSh=domainexample.com
```

## Overflow
The overflow build the wordlist for overflow purposes. You can set the quantity of payloads used, the initial payload, the end of payload list and the repeated payload.
```
-w Overflow=QUANTITY_OF_PAYLOADS,INIT_PAYLOAD:PAYLOAD:END_PAYLOAD
```
Example to get etc/passwd by Path Traversal:
```
./FuzzingTool.py -u https://domainexample.com/?page=$ -w Overflow=10,:../:etc/passwd
```
Example to make a stress request on target (blank payloads):
```
./FuzzingTool.py -u https://domainexample.com/ -w Overflow=50000
```

## DnsZone
The DNS Zone tries to build a wordlist, for SubdomainFuzzing purposes, based on a DNS Zone Transfer request for the target.
```
-w DnsZone=TARGET_HOST
```
Examples:
```
./FuzzingTool.py -u https://$.domainexample.com/ -w DnsZone
./FuzzingTool.py -u https://$.domainexample.com/ -w DnsZone=domainexample.com
```

## Robots
The robots build the wordlist for PathFuzzing purposes, using the target robots.txt.
```
-w Robots=TARGET_URL
```
Examples:
```
./FuzzingTool.py -u https://domainexample.com/$ -w Robots
./FuzzingTool.py -u https://domainexample.com/$ -w Robots=https://domainexample.com/
```

## DnsDumpster
The DnsDumpster tries to build a wordlist, for SubdomainFuzzing purposes, based on the content of the site dnsdumpster.com.
```
-w DnsDumpster=TARGET_HOST
```
Examples:
```
./FuzzingTool.py -u https://$.domainexample.com/ -w DnsDumpster
./FuzzingTool.py -u https://$.domainexample.com/ -w DnsDumpster=domainexample.com
```

# Encoders
 * To see all available encoders, see [Plugin encoders](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Advanced-Usage#plugin-encoders)

Encoders are used to encode a payload before sends it to a request. You can set multiple encoders to be used, and also chain these encoders to apply on a single payload instance. Here's some examples: We'll encode this payload `<script>alert();</script>`

## Using multiple encoders
```bash
./FuzzingTool.py -u https://mydomainexample.com/?search=$ -w '[<script>alert()\;</script>]' -e Html,Hex
```
It'll encode the payload as Html entities and Hexadecimal, resulting in 2 different payloads
 * New payload from Html: `&lt;script&gt;alert();&lt;/script&gt;`
 * New payload from Hex: `3c7363726970743e616c65727428293b3c2f7363726970743e`

## Using chained encoders
```bash
./FuzzingTool.py -u https://mydomainexample.com/?search=$ -w '[<script>alert()\;</script>]' -e Html@Hex
```
It'll encode the payload chained with Html entities and Hexadecimal, resulting in 1 different payload
 * New payload from Html@Hex: `266c743b7363726970742667743b616c65727428293b266c743b2f7363726970742667743b`

## Encoding by regex
On FuzzingTool you can also encode specific parts of a payload, by using regex. Here's an example with the same payload `<script>alert();</script>`:
```bash
./FuzzingTool.py -u https://mydomainexample.com/?search=$ -w '[<script>alert()\;</script>]' -e HtmlHex --encode-only '<|>|/'
```
It'll encode only the `< > /` characters from the payload, with HtmlHexadecimal
 * New payload from HtmlHex with regex: `&#x3c;script&#x3e;alert();&#x3c;&#x2f;script&#x3e;`

You can combine the options multiple encoders, chained encoders and encode by regex!

## Plugin encoders
### Hex
Encodes the payload into hexadecimal format.
```
-e Hex
```

### Base64
Encodes the payload into base64 format.
```
-e Base64
```

### Html
Escape HTML entities on payload.
```
-e Html
```

### HtmlDec
Encode payload to html decimal format
```
-e HtmlDec
```

### HtmlHex
Encode payload to html hexadecimal format.
```
-e HtmlHex
```

### Url
Replace special characters in string using the %xx escape. Letters, digits, and the characters '_.-~' are never quoted. If an encode level is not provided, the default is 1 for the encode level.
```
-e Url=ENCODE_LEVEL
```