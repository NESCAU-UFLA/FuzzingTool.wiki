## Description
FuzzingTool is a web penetration testing tool, that handles with fuzzing. After the test is completed, all possible vulnerable entries (and the response data) are saved on a report file. 

## Disclaimer
We're not responsible for the misuse of this tool. This project was created for educational purposes and should not be used in environments without legal authorization.

## References
FuzzingTool wouldn't be what it is today without these projects, I recommend you to take a look at them: 
 * [wfuzz](https://github.com/xmendez/wfuzz) - Web application fuzzer by [@Xavi Mendez](https://github.com/xmendez);
 * [dirsearch](https://github.com/maurosoria/dirsearch) - Web path scanner by [@Mauro Soria](https://github.com/maurosoria);
 * [Turbo Search](https://github.com/helviojunior/turbosearch) - The most powerfull Web Content Scanner by [@Helvio Junior](https://github.com/helviojunior);
 * [fuff](https://github.com/ffuf/ffuf) - Fast web fuzzer written in Go by [Fuff](https://github.com/ffuf);
 * [headerFuzzer.sh](https://github.com/bminossi/titaniumDigger/blob/main/headerFuzzer.sh) - A header fuzzer written in bash by [@Bruno Menozzi](https://github.com/bminossi)

## Table of Contents
 * [Getting Started](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Getting-Started)
   * [Installing](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Getting-Started#installing)
   * [Prerequisites](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Getting-Started#prerequisites)
 * [List of Execution Parameters](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/List-of-Execution-Parameters)
   * [Request options](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/List-of-Execution-Patameters/#request-options)
   * [Payload options](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/List-of-Execution-Patameters/#payload-options)
   * [Match options](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/List-of-Execution-Patameters/#match-options)
   * [Display options](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/List-of-Execution-Patameters/#display-options)
   * [More options](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/List-of-Execution-Patameters/#more-options)
 * [Usage Examples](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Usage-Examples)
   * [HTTP verb Fuzzing](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Usage-Examples#http-verb-fuzzing)
   * [Data Fuzzing](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Usage-Examples#data-fuzzing)
   * [URL Fuzzing](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Usage-Examples#url-fuzzing)
   * [Reading raw HTTP request](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Usage-Examples#reading-raw-http-request)
   * [Using multiple wordlists](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Usage-Examples#using-multiple-wordlists)
 * [Basic Usage](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Basic-Usage)
   * [Base results format](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Basic-Usage#base-results-format)
   * [Matching results](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Basic-Usage#matching-results)
   * [Default scanners](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Basic-Usage#default-scanners)
   * [Default dictionaries](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Basic-Usage#default-dictionaries)
   * [Blacklisting status codes](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Basic-Usage#blacklisting-status-codes)
 * [Advanced Usage](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Advanced-Usage)
   * [Plugin scanners](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Advanced-Usage#plugin-scanners)
   * [Plugin wordlists](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Advanced-Usage#plugin-wordlists)
   * [Encoders](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/Advanced-Usage#encoders)
 * [FuzzingTool Library](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/FuzzingTool-Library)
   * [API](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/FuzzingTool-Library#api)
   * [Library parameters](https://github.com/NESCAU-UFLA/FuzzingTool/wiki/FuzzingTool-Library#library-parameters)