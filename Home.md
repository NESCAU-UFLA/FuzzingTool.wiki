# The FuzzingTool Wiki

## Table of Contents



### List of Execution Parameters
| Argument | Required | Description | Default |
| :--- | :---: | :--- | :---: |
| `-h, --help` | Misc | Show the help menu and exit | |
| `-v, --version` | Misc | Show the current version and exit | |
| `-r` | Yes/No | Define the file with the request data (including target) | |
| `--scheme` | No | Define the scheme used in the URL | http |
| `-u` | Yes/No | Define the target URL | |
| `--data` | Yes/No | Define the POST data | |
| `--proxy` | No | Define the proxy | |
| `--proxies` | No | Define the file with a list of proxies | |
| `--cookie` | No | Define the HTTP Cookie header value | |
| `--timeout` | No | Define the request timeout | None |
| `-f` | Yes | Define the wordlist file with the payloads | |
| `--prefix` | No | Define the prefix used with payload |  |
| `--suffix` | No | Define the suffix used with payload |  |
| `--upper` | No | Set the uppercase flag for the payloads | |
| `--lower` | No | Set the lowercase flag for the payloads | |
| `--capitalize` | No | Set the capitalize flag for the payloads | |
| `-V, --verbose` | No | Enable the verbose mode | |
| `--delay` | No | Define the delay between each request | 0 |
| `-t` | No | Define the number of threads used in the tests | 1 |
| `--allowed-status` | No | Define the allowed status codes for responses to be saved on report | 200 |
| `-o` | No | Define the report format | txt |