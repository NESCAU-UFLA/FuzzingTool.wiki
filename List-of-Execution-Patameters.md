| Argument | Required | Description | Default |
| :--- | :---: | :--- | :---: |
| `-h, --help` | Misc | Show the help menu and exit | |
| `-v, --version` | Misc | Show the current version and exit | |

## Request options
| Argument | Required | Description | Default |
| :--- | :---: | :--- | :---: |
| `-r` | Yes/No | Define the file with the raw HTTP request (scheme not specified) | |
| `--scheme` | No | Define the scheme used in the URL | http |
| `-u` | Yes/No | Define the target URL | |
| `-X` | No | Define the request http verbs (method) | |
| `-d` | Yes/No | Define the request body data | |
| `--proxy` | No | Define the proxy | |
| `--proxies` | No | Define the file with a list of proxies | |
| `--cookie` | No | Define the HTTP Cookie header value | |
| `--timeout` | No | Define the request timeout (in seconds) | None |
| `--unfollow-redirects` | No | Stop to follow redirects | |

## Payload options
| Argument | Required | Description | Default |
| :--- | :---: | :--- | :---: |
| `-w` | Yes | Define the wordlist dictionary | |
| `--prefix` | No | Define the prefix used with payload |  |
| `--suffix` | No | Define the suffix used with payload |  |
| `--upper` | No | Set the uppercase case for the payloads | |
| `--lower` | No | Set the lowercase case for the payloads | |
| `--capitalize` | No | Set the capitalize case for the payloads | |
| `--bin` | No | Set the binary encode for the payloads | |
| `--hex` | No | Set the hexadecimal encode for the payloads | |
| `--htmlentity` | No | Set the html entities escape for the payloads | |

## Match options
| Argument | Required | Description | Default |
| :--- | :---: | :--- | :---: |
| `-Mc` | No | Match responses based on their status codes | 200 |
| `-Ms` | No | Match responses based on their length (in bytes) | |
| `-Mt` | No | Match responses based on their elapsed time (in seconds) | |
| `--scanner` | No | Define the custom scanner | |

## More options
| Argument | Required | Description | Default |
| :--- | :---: | :--- | :---: |
| `(-V, -V1) or -V2` | No | Enable the verbose mode (common or full verbose) | Disabled |
| `--delay` | No | Define the delay between each request (in seconds) | 0 |
| `-t` | No | Define the number of threads used in the tests | 1 |
| `-o` | No | Define the report format | txt |