**Note**: If you installed the app via pip, just replace the `./FuzzingTool.py` to `FuzzingTool`

## Custom scanners
### ReflectedScanner
The reflected scanner extends the <a href="https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Basic-Usage#datascanner" target="_blank">DataScanner</a>, checking if the payload was reflected on the response body.
```
--scanner ReflectedScanner
```
Example:
```
./FuzzingTool.py -u https://domainexample.com/?search=$ -w ~/wordlists/xss.txt --scanner ReflectedScanner
```

### GrepScanner
The grep scanner extends the <a href="https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Basic-Usage#datascanner" target="_blank">DataScanner</a>, searching for a match REGEX on response body.
```
--scanner GrepScanner=REGEX
```
Example:
```
./FuzzingTool.py -u https://domainexample.com/?id=$ -w ~/wordlists/sqli.txt --scanner GrepScanner='SQL Syntax'
```

## Custom dictionaries
### CrtDictionary
The crt dictionary build the wordlist for SubdomainFuzzing purposes, based on the content of https://crt.sh/.
```
-w CrtDictionary=DOMAIN
```
Example:
```
./FuzzingTool.py -u https://$.domainexample.com/ -w CrtDictionary=domainexample.com
```

### OverflowDictionary
The overflow dictionary build the wordlist for overflow purposes. You can set the quantity of payloads used, the initial payload, the end of payload list and the repeated payload.
```
-w OverflowDictionary=QUANTITY_OF_PAYLOADS,INIT_PAYLOAD:PAYLOAD:END_PAYLOAD
```
Example to get etc/passwd:
```
./FuzzingTool.py -u https://domainexample.com/$ -w OverflowDictionary=1000,:../:etc/passwd
```
Example to make a stress request on target (blank payloads):
```
./FuzzingTool.py -u https://domainexample.com/ -w OverflowDictionary=50000
```

## Encoders
### BinEncoder
Encodes the payload into binary format.
```
-e BinEncoder
```

### HexEncoder
Encodes the payload into hexadecimal format.
```
-e HexEncoder
```

### Base64Encoder
Encodes the payload into base64 format.
```
-e Base64Encoder
```

### HtmlEncoder
Escape HTML entities on payload.
```
-e HtmlEncoder
```

### UrlEncoder
Replace special characters in string using the %xx escape. Letters, digits, and the characters '_.-~' are never quoted. If a encode level is not provided, the default is 1 for the encode level.
```
-e HtmlEncoder=ENCODE_LEVEL
```