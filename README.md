Week 3 Project: Password Cracking Using John the Ripper

1. Project Overview

As part of the NetworkWALKS Cybersecurity Training Program (Batch B084M), this practical focused on cracking the password of a protected PDF document using John the Ripper on Ubuntu.

The exercise involved extracting the PDF hash, installing and configuring John the Ripper, and running the password-cracking process.

2. Objectives

- Install John the Ripper on Ubuntu.
- Explore Johnny, the graphical user interface for John the Ripper.
- Extract a password hash from a protected PDF document.
- Load the extracted hash into John the Ripper.
- Perform password cracking and document the result.
- Identify and troubleshoot installation challenges.

3. Tools and Technologies Used

Tool| Purpose
Ubuntu| Operating system used for the practical
John the Ripper| Password-cracking tool
Johnny| Graphical interface for John the Ripper
OnlineHashCrack PDF Hash Extractor| Used to extract the PDF hash
Terminal| Executed installation and cracking commands

4. John the Ripper Installation

I explored two installation methods on Ubuntu.

A. Installation Using APT

sudo apt update
sudo apt install john

Installed version: 1.9.0

The APT-installed version did not successfully load the extracted PDF hash during the practical.

B. Installation Using Snap

sudo snap install john-the-ripper

Installed version: 1.9.1-CE

To check whether PDF formats were supported, I used:

snap run john-the-ripper --list=formats | grep -i pdf

The output included PDF and PDF-OpenCL formats.

5. PDF Hash Extraction

I used the OnlineHashCrack PDF Hash Extractor to extract the hash from the password-protected PDF document.
https://www.onlinehashcrack.com/tools-pdf-hash-extractor.php

The extracted hash was copied into a text file named:

"hash1.txt"

The file was saved in the Music directory.

6. Password Cracking Process

I used the Snap installation of John the Ripper to process the extracted hash.

Command:

snap run john-the-ripper ~/Music/hash1.txt

John the Ripper successfully loaded one PDF password hash and proceeded with its cracking process.

The output showed that it used Single mode followed by a wordlist-based process.

7. Cracking Result

Status: Successfully cracked

Target: Protected PDF document

Hash type: PDF

Tool: John the Ripper 1.9.1-CE (Snap)

Recovered password: "password1"

To display the recovered result again, I used:

snap run john-the-ripper --show ~/Music/hash1.txt

8. Challenges Encountered

One challenge was that the APT-installed version of John the Ripper (1.9.0) did not successfully load the extracted PDF hash.

I installed another version using Snap (1.9.1-CE), checked its supported formats, and successfully completed the practical.

This allowed me to work with two installation methods and troubleshoot an issue encountered during the exercise.

9. Lessons and Experience

Through this practical, I gained hands-on experience with:

- Installing John the Ripper using APT and Snap.
- Using an online PDF hash extraction tool.
- Saving an extracted hash in a text file.
- Running John the Ripper from the Ubuntu terminal.
- Observing the password-cracking process.
- Troubleshooting an issue involving PDF hash support.

 10. Practical Screenshots

The following screenshots document the steps and results of this practical.

![Screenshot 1](Screenshots/PXL_20261127_141617775~2.jpg)
![Screenshot 2](Screenshots/PXL_20261127_223949299~2.jpg)
![Screenshot 3](Screenshots/PXL_20261127_225803020~2.jpg)
![Screenshot 4](Screenshots/PXL_20261127_234331791~3.jpg)

11. Conclusion

This practical provided an opportunity to work with John the Ripper and experience the process of cracking a password-protected PDF document.

It also highlighted the importance of troubleshooting when working with cybersecurity tools in a Linux environment.

Training Program: NetworkWALKS Cybersecurity Program
Batch: B084M

Special thanks to Sir Waqas Karim (CCEI) and the NetworkWALKS team for their guidance and support.

This practical was completed for educational purposes as part of my cybersecurity training.
