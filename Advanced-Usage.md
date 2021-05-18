**Note**: If you installed the app via pip, just replace the `./FuzzingTool.py` to `FuzzingTool`

## Custom scanners
### Reflected
The reflected scanner extends the <a href="https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Basic-Usage#datascanner" target="_blank">DataScanner</a>, checking if the payload was reflected on the response body.
```
--scanner Reflected
```
Example:
```
./FuzzingTool.py -u https://domainexample.com/?search=$ -w ~/wordlists/xss.txt --scanner Reflected
```

### Find
The grep scanner extends the <a href="https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Basic-Usage#datascanner" target="_blank">DataScanner</a>, searching for a match REGEX on response body.
```
--scanner Find=REGEX
```
Example:
```
./FuzzingTool.py -u https://domainexample.com/?id=$ -w ~/wordlists/sqli.txt --scanner Find='SQL Syntax'
```

## Custom dictionaries
### CrtSh
The crtsh dictionary build the wordlist for SubdomainFuzzing purposes, based on the content of https://crt.sh/.
```
-w CrtSh=DOMAIN
```
Example:
```
./FuzzingTool.py -u https://$.domainexample.com/ -w CrtSh=domainexample.com
```

### Overflow
The overflow dictionary build the wordlist for overflow purposes. You can set the quantity of payloads used, the initial payload, the end of payload list and the repeated payload.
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
The DNS Zone dictionary tries to build a wordlist, for SubdomainFuzzing purposes, based on a DNS Zone Transfer request for the target.
```
-w DnsZone=DOMAIN
```
Example:
```
./FuzzingTool.py -u https://$.domainexample.com/ -w DnsZone=domainexample.com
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

### Url
Replace special characters in string using the %xx escape. Letters, digits, and the characters '_.-~' are never quoted. If an encode level is not provided, the default is 1 for the encode level.
```
-e Url=ENCODE_LEVEL
```