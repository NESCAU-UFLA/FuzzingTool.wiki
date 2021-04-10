**Note**: If you installed the app via pip, just replace the `./FuzzingTool.py` to `FuzzingTool`

## Default scanners
### Base results format
The base result for all the scanners include this format (at least):
```
{ requestIndex, requestMethod, payload, RTT, requestElapsedTime, responseElapsedTime, responseStatus, responseLength, responseQuantityOfWords, responseQuantityOfLines }
```

### Matching results
Every scanner does a match analysis on FuzzingTool result before any other specific scan.
You can match results based on response: status code `-Mc`, length `-Ms` and elapsed time `-Mt`. 

**Match by status code**: Set a single, a list or a range of status code to match.
```
-Mc 500 # Set only status code 500
-Mc 200,301,302 # Set a list of status codes; including 200, 301 and 302
-Mc 500-600 # Set a range of status codes; 500 <= status <= 600
-Mc 200,301,302,500-600 # Combination of the previous examples
```

**Match by length**: Set a length to match (in bytes)
```
-Ms 1000 # Set the response size to match greater than 1000 bytes
```

**Match by elapsed time**: Set a time (RTT) to match (in seconds)
```
-Mt 30 # Set the request+response elapsed time to match greater than 30 seconds
```

Combine match options to perform a precise analysis.
```
$ ./FuzzingTool.py -u https://mydomainexample.com/post.php?id= -w ~/wordlists/sqli.txt -Mc 500 -Mt 20 -t 50
```

### DataScanner
The DataScanner is the default scanner for DataFuzzing type of fuzzing. This scanner add two new attributes for the result:
```
FuzzingToolResult += { payloadLength, responseBodyText }
```

### PathScanner
The PathScanner is the default scanner for URL PathFuzzing type of fuzzing. This scanner add one new attribute for the result, and change the payload attribute value to the URL path:
```
FuzzingToolResult['payload'] = urlPath
FuzzingToolResult += { redirected }
```

### SubdomainScanner
The SubdomainScanner is the default scanner for URL SubdomainFuzzing type of fuzzing. This scanner add one new attributes for the result:
```
FuzzingToolResult += { targetIp }
```