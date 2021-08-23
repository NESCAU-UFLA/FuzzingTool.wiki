**Note**: If you installed the app via pip, just replace the `./FuzzingTool.py` to `FuzzingTool`

## Plugin scanners
### Reflected
The reflected scanner checks if the payload was reflected on the response body.
```
--scanner Reflected
```
Example:
```
./FuzzingTool.py -u https://domainexample.com/?search=$ -w ~/wordlists/xss.txt --scanner Reflected
```

### Find
The find scanner searches for a match REGEX on response body.
```
--scanner Find=REGEX
```
Example:
```
./FuzzingTool.py -u https://domainexample.com/?id=$ -w ~/wordlists/sqli.txt --scanner Find='SQL Syntax'
```

### Grep
Grep content based on a regex match into the response body.
```
--scanner Grep=REGEX[;REGEX]*
```
Example: Grep emails during the path discovery. Only accept the result if grep an email.
```
./FuzzingTool.py -u https://domainexample.com/$ -w 'Robots;~/wordlists/paths.txt' --scanner Grep=email
```

## Plugin wordlists
### CrtSh
The crtsh build the wordlist for SubdomainFuzzing purposes, based on the content of https://crt.sh/.
```
-w CrtSh=TARGET_HOST
```
Examples:
```
./FuzzingTool.py -u https://$.domainexample.com/ -w CrtSh
./FuzzingTool.py -u https://$.domainexample.com/ -w CrtSh=domainexample.com
```

### Overflow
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

### DnsZone
The DNS Zone tries to build a wordlist, for SubdomainFuzzing purposes, based on a DNS Zone Transfer request for the target.
```
-w DnsZone=TARGET_HOST
```
Examples:
```
./FuzzingTool.py -u https://$.domainexample.com/ -w DnsZone
./FuzzingTool.py -u https://$.domainexample.com/ -w DnsZone=domainexample.com
```

### Robots
The robots build the wordlist for PathFuzzing purposes, using the target robots.txt.
```
-w Robots=TARGET_URL
```
Examples:
```
./FuzzingTool.py -u https://domainexample.com/$ -w Robots
./FuzzingTool.py -u https://domainexample.com/$ -w Robots=https://domainexample.com/
```

### DnsDumpster
The DnsDumpster tries to build a wordlist, for SubdomainFuzzing purposes, based on the content of the site dnsdumpster.com.
```
-w DnsDumpster=TARGET_HOST
```
Examples:
```
./FuzzingTool.py -u https://$.domainexample.com/ -w DnsDumpster
./FuzzingTool.py -u https://$.domainexample.com/ -w DnsDumpster=domainexample.com
```

## Encoders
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