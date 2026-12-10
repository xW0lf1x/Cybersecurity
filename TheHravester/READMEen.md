🇬🇧 English

1. Description

This lab uses theHarvester, an OSINT (Open Source Intelligence) tool designed to collect publicly available information related to a domain or organization.

It can gather information such as:

Email addresses.

Subdomains and hostnames.

IP addresses.

URLs and other target-related information.

The tool queries different public sources to support the initial reconnaissance phase of a security assessment.

2. Objectives

Become familiar with theHarvester.

Understand OSINT and passive reconnaissance.

Collect publicly available information about a domain.

Identify potential subdomains and email addresses.

Learn how to save and analyze collected results.

3. Environment and Tools

Tool

Purpose

Kali Linux

Security testing operating system

theHarvester

OSINT information gathering

Linux Terminal

Command execution

4. Procedure

4.1. Check the installation

theHarvester -h

Displays the tool's help information and available options.

4.2. Perform a search

Example of a query using passive sources:

theHarvester -d example.com -b crtsh,certspotter

-d: specifies the domain to investigate.

-b: selects the information sources to query.

crtsh,certspotter: sources related to public certificate records.

example.com is a reserved example domain. In a real lab, it should be replaced with a domain you own or are explicitly authorized to investigate.

4.3. Save the results

theHarvester -d example.com -b crtsh,certspotter -f report

The -f option saves the results into report files, including JSON, JSONL and XML formats in current versions.

4.4. Analyze the results

After the search is complete, review the collected information to identify:

Discovered email addresses.

Subdomains associated with the domain.

Hostnames.

IP addresses and other available information.

Sources that provided the findings.

5. Results

The tool helps consolidate publicly available information from different sources.

Actual results depend on the queried domain, selected sources and provider availability. An empty result does not necessarily mean the scan failed.

Results obtained during my lab:

Target domain: [Add authorized domain]

Sources used: [Add sources]

Email addresses found: [Add results]

Subdomains found: [Add results]

Other findings: [Add results]

6. Skills Acquired

Use of OSINT tools.

Passive domain reconnaissance.

Subdomain and email address discovery.

Querying public information sources.

Result interpretation and storage.

Use of cybersecurity tools in Kali Linux.

7. Responsible Use

This lab is conducted for educational and learning purposes. Queries must be limited to domains you own or have explicit permission to investigate.

📁 Suggested Repository Structure

theharvester-osint/
│
├── README.md
│
└── screenshots/
    ├── 01-installation.png
    ├── 02-help-menu.png
    ├── 03-osint-scan.png
    └── 04-results.png

Note: Replace the example values with your actual lab results. Avoid publishing sensitive information, API keys or data collected without authorization.
