🇬🇧 English

📌 Description

Cybersecurity lab focused on password auditing using John the Ripper, a tool used to assess the strength of passwords stored as hashes.

The main objective was to perform a Dictionary Attack against a set of provided password hashes in a controlled laboratory environment, identifying and recovering weak passwords.

The practice involved three different password hashing formats: MD5crypt, SHA-256crypt and SHA-512crypt.

🎯 Objectives

Become familiar with John the Ripper.

Understand how dictionary attacks work.

Identify different password hash formats.

Perform password auditing using wordlists.

Understand the differences between MD5crypt, SHA-256crypt and SHA-512crypt.

Interpret the results obtained during the auditing process.

Manage files and directories through the Linux terminal.

🛠️ Tools and Technologies

Tool

Description

Kali Linux

Operating system used for auditing.

John the Ripper

Password auditing and recovery tool.

VirtualBox

Virtualization environment.

Linux Terminal

Command-line administration.

Wordlist

Dictionary containing potential passwords.

🔍 Lab Procedure

1. Environment Preparation

Starting Kali Linux in VirtualBox.

Configuring a shared folder between the host system and the virtual machine.

Checking the required files.

Creating a personal working directory.

2. File Organization

Two main files were used:

hashes.txt: contains the password hashes to be audited.

diccionario.txt: contains the potential passwords used during the attack.

Both files were copied into a working directory within Kali Linux to simplify file management and avoid potential permission issues.

3. Dictionary Attack

John the Ripper was used to test dictionary entries against the provided password hashes.

MD5crypt:

john --wordlist=./diccionario.txt ./hashes.txt

SHA-256crypt:

john --format=sha256crypt --wordlist=./diccionario.txt ./hashes.txt

SHA-512crypt:

john --format=sha512crypt --wordlist=./diccionario.txt ./hashes.txt

4. Results Verification

The --show option was used to display the passwords successfully recovered.

john --show --format=md5crypt ./hashes.txt

john --show --format=sha256crypt ./hashes.txt

john --show --format=sha512crypt ./hashes.txt

To display all recovered results:

john --show ./hashes.txt

📊 Results

All eight password hashes provided in the lab were successfully recovered through dictionary attacks.

Format

Identifier

Result

MD5crypt

$1$

2/2 recovered

SHA-256crypt

$5$

2/2 recovered

SHA-512crypt

$6$

4/4 recovered

Total



8/8 recovered

📚 Skills Acquired

Practical use of John the Ripper.

Dictionary attack execution.

Password hash format identification.

Understanding MD5crypt, SHA-256crypt and SHA-512crypt.

Understanding the concept of salt.

John the Ripper session and result interpretation.

Linux file and directory management.

Command-line operations for password auditing.

⚠️ Testing Environment

All tests were conducted in a controlled laboratory environment for educational purposes.

The practice focused exclusively on auditing provided password hashes, without interacting with external systems or real user accounts.

Category: Cybersecurity · Password Auditing · Ethical Hacking

Tools: Kali Linux · John the Ripper · VirtualBox

Techniques: Dictionary Attack · Hash Identification · Password Recovery
