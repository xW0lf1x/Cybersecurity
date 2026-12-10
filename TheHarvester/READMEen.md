🇬🇧 English

Description

A reconnaissance and information-gathering lab using theHarvester, an OSINT tool designed to collect publicly available information about domains and organizations.

Objectives

Learn how to use theHarvester.

Understand OSINT reconnaissance.

Gather publicly available domain information.

Identify email addresses, subdomains and hostnames.

Analyze collected information.

Tools Used

Kali Linux

theHarvester

Linux Terminal

Procedure

1. Check the tool

theHarvester -h

2. Perform a search

theHarvester -d example.com -b crtsh,certspotter

3. Save the results

theHarvester -d example.com -b crtsh,certspotter -f report

4. Analyze the collected information

Review the results to identify:

Email addresses.

Subdomains.

Hostnames.

IP addresses.

Public information sources.

Results

This lab demonstrates how to collect and analyze publicly available information about a domain using OSINT techniques.

Results depend on the target domain and the selected information sources.

Skills Acquired

Passive reconnaissance.

OSINT techniques.

Subdomain enumeration.

Public information gathering.

Use of reconnaissance tools in Kali Linux.

Disclaimer: This practice is intended for educational purposes and should only be performed on domains you own or are authorized to investigate.
