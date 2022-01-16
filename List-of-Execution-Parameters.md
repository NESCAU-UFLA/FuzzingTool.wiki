| Argument | Required | Description | Default |
| :--- | :---: | :--- | :---: |
| `-h, --help` | Misc | Show the help menu and exit | |
| `-v, --version` | Misc | Show the current version and exit | |

## Target options
| Argument | Required | Description | Default |
| :--- | :---: | :--- | :---: |
| `-r FILE` | Yes/No | Define the file with the raw HTTP request (scheme not specified) | |
| `-u URL` | Yes/No | Define the target URL | |

## Request options
| Argument | Required | Description | Default |
| :--- | :---: | :--- | :---: |
| `--scheme SCHEME` | No | Define the scheme used in the URL | http |
| `-X METHOD` | No | Define the request http verbs (method) | |
| `-d DATA` | No | Define the request body data | |
| `--proxy PROXY` | No | Define the proxy | |
| `--proxies FILE` | No | Define the file with a list of proxies | |
| `--cookie COOKIE` | No | Define the HTTP Cookie header value | |
| `--timeout TIMEOUT` | No | Define the request timeout (in seconds) | |
| `--follow-redirects` | No | Force to follow redirects | False |

## Wordlist options
| Argument | Required | Description | Default |
| :--- | :---: | :--- | :---: |
| `-w WORDLIST` | Yes | Define the wordlists with the payloads | |
| `--unique` | No | Removes duplicated payloads from the final wordlist | False |
| `-e ENCODER` | No | Define the encoder used on payloads | |
| `--encode-only REGEX` | No | Define the regex pattern to use in the encoder | |
| `--prefix PREFIX` | No | Define the prefix used with payload |  |
| `--suffix SUFFIX` | No | Define the suffix used with payload |  |
| `--upper` | No | Set the uppercase case for the payloads | False |
| `--lower` | No | Set the lowercase case for the payloads | False |
| `--capitalize` | No | Set the capitalize case for the payloads | False |

## Match options
| Argument | Required | Description | Default |
| :--- | :---: | :--- | :---: |
| `-Mc STATUS` | No | Match responses based on their status codes | |
| `-Ms LENGTH` | No | Match responses based on their length (in bytes) | |
| `-Mt TIME` | No | Match responses based on their elapsed time (in seconds) | |
| `-Mw QTY_WORDS` | No | Match responses based on their quantity of words on body | |
| `-Ml QTY_LINES` | No | Match responses based on their quantity of lines on body | |
| `--scanner SCANNER` | No | Define the scanner plugin | |

## Display options
| Argument | Required | Description | Default |
| :--- | :---: | :--- | :---: |
| `-S, --simple-output` | No | Set the simple display output mode (affects labels) | False |
| `-V, -V1` | No | Set the common verbose output mode | False |
| `-V2` | No | Set the detailed verbose output mode | False |
| `--no-colors` | No | Disable the colors of the program | False |

## More options
| Argument | Required | Description | Default |
| :--- | :---: | :--- | :---: |
| `--delay DELAY` | No | Define the delay between each request (in seconds) | 0 |
| `-t THREADS` | No | Define the number of threads used in the tests | 1 |
| `-o REPORT` | No | Define the report name and/or format | txt |
| `--blacklist-status STATUS:ACTION` | No | Blacklist status codes from response, and take an action when one is detected | |