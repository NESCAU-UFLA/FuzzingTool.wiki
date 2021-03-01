**Note**: If you installed the app via pip, just replace the `./FuzzingTool.py` to just `FuzzingTool`.

## Data Fuzzing
### GET Request
On this example, you set the GET variable 'id' as an entry for the fuzzing test. The parameter values are read from the file 'sqli.txt'.
```
$ ./FuzzingTool.py -u http://mydomainexample.com/post.php?id= -f /home/profile/wordlists/sqli.txt -o blind_sqli.csv
```
If you want to test more than one parameter, you can just do something like that on url:
```
http://mydomainexample.com/post.php?id=$&user=$
```

### POST Request
On this example, you set the POST variables 'login' and 'passw' as entries for the fuzzing test; and also sets the fixed value 'login' for 'user' variable.
```
$ ./FuzzingTool.py -f /home/profile/wordlists/sqli.txt -u http://mydomainexample.com/controller/user.php --data 'login&passw&user=login'
```

**Keep in mind**: FuzzingTool will ask you for a data comparator, to be used for exclude responses based on length or time. But the app looks first for the response status code before look at these elements. So, if you are testing Blind SQLi Time-Based, make sure to allow status code 500 if the server raises internal server error responses.

## URL Fuzzing
You can set the payload mode on URL for the fuzzing test. It's based on the variable '$' position too.
### Path Scanning
Example for path scanning (added suffixes to the payload):
```
$ ./FuzzingTool.py -f /home/profile/wordlists/paths.txt -u http://mydomainexample.com/$ --suffix .php,.html
```
If your file paths.txt looks like this:
```
wp-admin
administration
admin-page
```
Your payloads will be:
```
wp-admin.php
wp-admin.html
administration.php
administration.html
admin-page.php
admin-page.html
```

You can also make subpath scanning, see these urls:
```
http://mydomainexample.com/scripts/$ # <-- subpath inside 'scripts' directory
http://mydomainexample.com/$/admin.php # <-- enumerate paths
```

### Subdomain Scanning
Example for subdomain scanning:
```
$ ./FuzzingTool.py -f /home/profile/wordlists/subdomains.txt -u http://$.mydomainexample.com/ --timeout 4 -V -o subdomains.json
```

## Reading raw HTTP request
On this example, you can read the request content (headers, target, data and method) from a file.
```
$ ./FuzzingTool.py -r /home/profile/wordlists/raw-http.txt -f sqli.txt -V
```

### POST Request
Here we've two examples of raw POST request format. The first one is about the raw data sended to server during the request.
```
POST /controller/user.php HTTP/1.1
Host: localhost
User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:85.0) Gecko/20100101 Firefox/85.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Content-Type: application/x-www-form-urlencoded
Content-Length: 40
Origin: http://localhost
Connection: keep-alive
Referer: http://localhost/index.php
Cookie: PHPSESSID=agkkekwsukpvurjmfcasaslj61l
Upgrade-Insecure-Requests: 1

User=Login&Login=usr&Pass=usr
```

This other is a modified version of the raw, to be readable for the FuzzingTool. Note that the POST data was changed, and removed the Cookie from the HTTP Header (we don't want to send the Cookie as part of the request on this example).
```
POST /controller/user.php HTTP/1.1
Host: localhost
User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:85.0) Gecko/20100101 Firefox/85.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Content-Type: application/x-www-form-urlencoded
Content-Length: 40
Origin: http://localhost
Connection: keep-alive
Referer: http://localhost/index.php
Upgrade-Insecure-Requests: 1

User=Login&Login=$&Pass=$
```

### GET Request
Raw http example for GET request:
```
GET /post.php?id=5 HTTP/1.1
Host: localhost
User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:85.0) Gecko/20100101 Firefox/85.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Content-Type: application/x-www-form-urlencoded
Origin: http://localhost
Connection: keep-alive
Referer: http://localhost/index.php
Cookie: PHPSESSID=agkkekwsukpvurjmfcasaslj61l
Upgrade-Insecure-Requests: 1
```
On this example we'll make both GET parameter fuzzing, and also HTTP headers fuzzing (look the Cookie header):
```
GET /post.php?id=$ HTTP/1.1
Host: localhost
User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:85.0) Gecko/20100101 Firefox/85.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Content-Type: application/x-www-form-urlencoded
Origin: http://localhost
Connection: keep-alive
Referer: http://localhost/index.php
Cookie: PHPSESSID=$agkkekwsukpvurjmfcasaslj61l$
Upgrade-Insecure-Requests: 1
```

### Path scanning
```
GET /$ HTTP/1.1
Host: localhost
User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:85.0) Gecko/20100101 Firefox/85.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Content-Type: application/x-www-form-urlencoded
Origin: http://localhost
Connection: keep-alive
Referer: http://localhost/index.php
Cookie: PHPSESSID=agkkekwsukpvurjmfcasaslj61l
Upgrade-Insecure-Requests: 1
```

### Subdomain scanning
```
GET / HTTP/1.1
Host: $.mydomainexample.com
User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:85.0) Gecko/20100101 Firefox/85.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Content-Type: application/x-www-form-urlencoded
Origin: http://localhost
Connection: keep-alive
Referer: http://localhost/index.php
Cookie: PHPSESSID=agkkekwsukpvurjmfcasaslj61l
Upgrade-Insecure-Requests: 1
```

**Note**: FuzzingTool can't determine what is the url scheme based on the file. The default scheme is http. If you want to set a custom scheme, insert the argument `--scheme`
```
$ ./FuzzingTool.py -r /home/profile/wordlists/raw-http.txt -f sqli.txt --scheme https -V
```