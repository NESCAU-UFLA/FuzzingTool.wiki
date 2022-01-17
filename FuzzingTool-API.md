```python3
from fuzzingtool.api import fuzz


```

| CLI | API Param | Type | Description |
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
| `--scanner` | `scanner=` | str | Define the scanner plugin |
| `-S` | `simple_output=` | bool | Set the simple display output mode (affects result output) |
| `--delay` | `delay=` | float | Define the delay between each request (in seconds) |
| `-t` | `threads=` | int | Define the number of threads used in the tests |
| `--blacklist-status` | `blacklist_status=` | str | Blacklist status codes from response, and take an action when one is detected |