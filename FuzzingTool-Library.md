# API
## Quick demo
### Code
```python3
from fuzzingtool.api import fuzz
from fuzzingtool.objects import Result

def result_callback(result: Result, valid: bool):
    if valid:
        print(result)

fuzz(
    url="http://testphp.vulnweb.com/FUZZ",
    wordlist="/home/vitor/wordlists/paths.txt",
    res_callback=result_callback
)
```

### Output
```
login.php                      [Code 200 | RTT   235 ms | Size    5.39 KB | Words    432 | Lines   119]
|_ redirected: 
images/                        [Code 200 | RTT   220 ms | Size     377 B  | Words     21 | Lines     8]
|_ redirected: 
cgi-bin/                       [Code 403 | RTT   209 ms | Size     276 B  | Words     28 | Lines     9]
|_ redirected:  
.idea                          [Code 301 | RTT   209 ms | Size     169 B  | Words     11 | Lines     7]
|_ redirected: http://testphp.vulnweb.com/.idea/
```

# Library parameters
## Callbacks
| Lib Param | Arguments | Description |
| :--- | :--- | :--- |
| `res_callback=` | result: Result,<br/>valid: bool | The callback function for the results |
| `req_ex_callback=` | error: Error | The callback function for the request exceptions |
| `invalid_host_callback=` | error: Error | The callback function for the invalid hostnames |

## Vars
| CLI | Lib Param | Type | Description |
| :--- | :--- | :--- | :--- |
| `-u` | `url=` | str | Define the target URL |
| `-r` | `raw_http=` | str | Define the file with the raw HTTP request (scheme not specified) |
| `--scheme` | `scheme=` | str | Define the scheme used in the URL |
| `-X` | `method=` | str | Define the request http verbs (method) |
| `-d` | `data=` | str | Define the request body data |
| `--proxy` | `proxy=` | str | Define the proxy |
| `--proxies` | `proxies=` | str | Define the file with a list of proxies |
| `--cookie` | `cookie=` | str | Define the HTTP Cookie header value |
| `--timeout` | `timeout=` | int | Define the request timeout (in seconds) |
| `--follow-redirects` | `follow_redirects=` | bool | Force to follow redirects |
| `-w` | `wordlist=` | str | Define the wordlists with the payloads |
| `--unique` | `unique=` | bool | Removes duplicated payloads from the final wordlist |
| `-e` | `encoder=` | str | Define the encoder used on payloads |
| `--encode-only` | `encode_only=` | str | Define the regex pattern to use in the encoder |
| `--prefix` | `prefix=` | str | Define the prefix used with payload | 
| `--suffix` | `suffix=` | str | Define the suffix used with payload | 
| `--upper` | `upper=` | bool | Set the uppercase case for the payloads |
| `--lower` | `lower=` | bool | Set the lowercase case for the payloads |
| `--capitalize` | `capitalize=` | bool | Set the capitalize case for the payloads |
| `-Mc` | `match_status=` | str | Match responses based on their status codes |
| `-Mt` | `match_time=` | str | Match responses based on their elapsed time (in seconds) |
| `-Ms` | `match_size=` | str | Match responses based on their body length (in bytes) |
| `-Mw` | `match_words=` | str | Match responses based on their quantity of words on body |
| `-Ml` | `match_lines=` | str | Match responses based on their quantity of lines on body |
| `-Mr` | `match_regex=` | str | Match responses based on a regex |
| `-Fc` | `filter_status=` | str | Exclude responses based on status code(s), separated by comma if more than one |
| `-Fr` | `filter_regex=` | str | Exclude responses based on a regex |
| `--scanner` | `scanner=` | str | Define the scanner plugin |
| `-S` | `simple_output=` | bool | Set the simple display output mode (affects result output) |
| `-t` | `threads=` | int | Define the number of threads used in the tests |
| `--delay` | `delay=` | float | Define the delay between each request (in seconds) |
| `--blacklist-status` | `blacklist_status=` | str | Blacklist status codes from response, and take an action when one is detected |
| `--recursive` | `recursive=` | bool | Set recursive mode for each directory found on path fuzzing |
| `--max-rlevel` | `max_rlevel=` | int | Define the maximum recursion level from jobs (default: 1) |
| `--replay-proxy` | `replay_proxy=` | str | Define the proxy to replay request when found matched results |