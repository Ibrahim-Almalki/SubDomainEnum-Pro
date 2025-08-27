# SubDomainEnum-Pro
A robust and resilient subdomain enumeration toolkit designed to overcome the common pitfalls of automated scanners. This project enhances tools like Sublist3r to perform large-scale, multi-source discovery, effectively handling search engine blocking, API rate limiting, and parsing errors to map a target's complete external attack surface.

Features
Multi-Source Enumeration: Aggressively queries over a dozen critical sources including:

Search Engines (Google, Bing, Yahoo, Baidu, Ask)

Security Databases (VirusTotal, ThreatCrowd, Netcraft)

Certificate Transparency Logs (SSL Certificates)

DNS Data (DNSdumpster, PassiveDNS)

Error Resilience: Specifically designed to handle and log common failures (blocking, timeouts, parsing errors) without crashing, ensuring maximum data collection.

Parallel Processing: Utilizes multiprocessing for faster enumeration across all sources.

Comprehensive Output: Generates clean, sorted, and unique lists of subdomains, from common (www, mail) to obscure development and API endpoints.

Forked & Enhanced: Based on the excellent Sublist3r by Ahmed Aboul-Ela, with fixes for modern Python and web scraping challenges.

Installation
Clone the Repository:

bash
git clone https://github.com/your-username/SubDomainEnum-Pro.git
cd SubDomainEnum-Pro
Install Python Dependencies:

bash
pip install -r requirements.txt
Core dependencies include requests, dnspython, and argparse.

Usage
Basic usage is simple. The tool will run all available enumeration modules against the target domain.

bash
python3 subdomainenum.py -d example.com
Save results to a file:

bash
python3 subdomainenum.py -d google.com -o google_subdomains.txt
Enable verbose output to see real-time progress and errors:

bash
python3 subdomainenum.py -d example.com -v
Example Output
text
[*] Enumerating subdomains now for google.com
[*] Searching now in Baidu..
[*] Searching now in Yahoo..
[*] Searching now in Google..
[*] Warning: Google probably now is blocking our requests
[*] Searching now in Netcraft..
[*] Process DNSdumpster-8: Error (CSRF Token Missing) - Continuing...
[*] Finished enumeration. Total Unique Subdomains Found: 250
accounts.google.com
ads.google.com
ai.google.com
chat.usercontent.google.com
cloud.google.com
colab.research.google.com
developers.google.com
...
www.google.com
Project Structure
text
SubDomainEnum-Pro/
│
├── src/
│   ├── subdomainenum.py       # Main entry point, argument handling
│   ├── enumerator.py          # Core enumeration logic and thread management
│   ├── sources/               # Modules for each data source
│   │   ├── google.py
│   │   ├── bing.py
│   │   ├── netcraft.py
│   │   └── dnsdumpster.py     # (With enhanced error handling)
│   └── utils/
│       ├── helper.py          # DNS resolution, output formatting
│       └── error_handler.py   # Centralized error logging and recovery
│
├── outputs/                   # Default directory for result files
├── requirements.txt
└── README.md
Common Challenges & Solutions
This tool is built for the real world, where enumeration often fails:

IndexError: list index out of range: Fixed by adding robust checks for missing CSRF tokens in APIs like DNSdumpster.

Warning: Invalid escape sequence: Resolved Python 3 syntax warnings in regular expressions.

[X] is probably blocking our requests: The tool logs these warnings and continues, ensuring one blocked source doesn't stop the entire process.

Source Timeouts: Implemented configurable timeouts and retries for unreliable sources.

Disclaimer & Responsible Use
This project is intended for security research and authorized penetration testing only.

You must have explicit permission to scan the target domain. Unauthorized scanning is illegal and unethical.

The developers are not responsible for any misuse or damage caused by this tool.

Respect robots.txt and the terms of service of the data sources (Google, VirusTotal, etc.). Overly aggressive scanning may get your IP address blocked.
