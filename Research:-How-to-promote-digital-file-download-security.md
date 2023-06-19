# File download

This is the file download for a pdf of the research, but you can also read it below.

[Onderzoek file downloads.pdf](https://github.com/Marijn459595/characterbuilder/files/11771536/Onderzoek.file.downloads.pdf)

# How to promote digital file download security

## What is the significance of file download security? (Library/ Literature Study, Field/ Observation)

Nowadays, a significant portion of people’s lives takes place online, on the internet. This means the internet contains more data than ever about everyone, so ensuring you are always secure while surfing the web is essential. A critical part of this is file download security. Downloading a file allows users to get data onto their computer or phone without manually copying it. This makes it very easy to get all sorts of information. However, users must trust that the file they are downloading is the file they are looking for and not something else entirely. It is increasingly effortless for malicious people to create deceptive files that appear innocent at first glance but include harmful viruses or malware. Because of this, file download security has become a critical concern in protecting users’ devices, sensitive information, and overall online safety. Implementing effective download security measures is vital for preserving data security to foster trust between users and their digital ecosystem.

## What are the risks of downloading files from the internet? (Library/ Literature Study, Field/ Observation)

In today’s digital age, downloading files from the internet exposes users to multiple security threats. By being aware of these threads, one can more effectively ensure their safety while downloading files.

### What is malware?

Malware, as defined by Cambridge Dictionary, is “software that is designed to damage the information on other people’s computers, and prevent the computers from working normally”. Malware is short for “Malicious Software” and is a catch-all term for viruses, spyware, worms, browser hijackers, trojans and other types of malicious software.

### Common security threats related to file downloads

#### Drive-by Downloads

Just opening a compromised web page could allow dangerous code to install on your device. You just need to visit or “drive by” a web page, without stopping to click or accept any software, and the malicious code can download in the background to your device. A drive-by download refers to the unintentional download of a virus or malicious software (malware) onto your computer or mobile device. A drive-by download will usually take advantage of (or “exploit”) a browser, app, or operating system that is out of date and has a security flaw. This initial code that is downloaded is often very small (so you probably wouldn’t notice it), since its job is often simply to contact another computer where it can pull down the rest of the code onto your smartphone, tablet, or computer. Often, a web page will contain several different types of malicious code, in hopes that one of them will match a weakness on your computer. [(What is a "Drive-By" Download?, n.d.)](https://www.mcafee.com/learn/drive-by-download/#:~:text=A%20drive%2Dby%20download%20refers,and%20has%20a%20security%20flaw.)

#### File Spoofing

Spoofing, as it pertains to cybersecurity, is when someone or something pretends to be something else in an attempt to gain our confidence, get access to our systems, steal data, steal money, or spread malware [(What is spoofing? Spoofing definition, n.d.)](https://www.malwarebytes.com/spoofing#:~:text=Spoofing%20is%20when%20someone%20or,steal%20data%2C%20or%20spread%20malware.). In the context of file downloads, this means that a file will pretend to be a different file. For example, a file can pose as a regular Word document while, in reality, being a virus. Once you’ve downloaded and opened the file and realised this is not the one you wanted to download, it is already too late.

#### File Tampering

The Cambridge Dictionary defines " tampering " as “the action of touching or making changes to something that you should not, usually when you are trying to damage it or do something illegal”. In the context of file downloads, this means that a file that used to be a regular, run-of-the-mill file has been changed after uploading. When the creator of the file uploaded it to the website, there was nothing wrong with it, but since then, it has been changed and replaced with a virus.

#### Fileless Malware

Fileless malware is a type of malicious activity that uses native, legitimate tools built into a system to execute a cyber attack. Unlike traditional malware, fileless malware does not require an attacker to install any code on a target’s system, making it hard to detect. [(Baker, 2023)](https://www.crowdstrike.com/cybersecurity-101/malware/fileless-malware/)

#### Man-in-the-Middle Attack (MitM)

A man-in-the-middle (MiTM) attack is a type of cyber attack in which the attacker secretly intercepts and relays messages between two parties who believe they are communicating directly with each other. The attack is a type of eavesdropping in which the attacker intercepts and then controls the entire conversation. [(Yasar, n.d.)](https://www.techtarget.com/iotagenda/definition/man-in-the-middle-attack-MitM)

#### Zero-day Exploits

A zero-day vulnerability, at its core, is a flaw. It is an unknown exploit in the wild that exposes a vulnerability in software or hardware and can create complicated problems well before anyone realizes something is wrong. A zero-day attack happens once that flaw, or software/hardware vulnerability, is exploited and attackers release malware before a developer has an opportunity to create a patch to fix the vulnerability—hence “zero-day.” [(What Is a Zero-Day Exploit?, n.d.)](https://www.trellix.com/en-us/security-awareness/cybersecurity/what-is-a-zero-day-exploit.html)

### Implications of compromised file downloads

With all of these threats explained you might be wondering what the ramifications of such malware could be. The following are some examples of what can happen because of a virus.

#### Data loss or theft

One consequence of malware can be data loss or theft. This means someone could steal and sell your data on the Dark Web. This data is not limited to the files you download. Once the malware has been installed onto your computer or phone, it is no longer confined to its download location but can get access to your entire device, accessing your call history, your chat messages with other people and even passwords and banking information.

#### Reputational damage

If you accidentally download a piece of malware somewhere and, before realising it is harmful, distribute it to others, it can impact your reputation. You might be seen as less trustworthy, and it can ruin your relationships with co-workers, friends, or even family. For a business, it can also lead to a loss of customer trust, which can cause a company to lose face and even go bankrupt in the long run.

#### Disruption of operations

Above all, finding and solving an issue caused by malware will almost always take up a lot of time, causing you to have less time to focus on more productive things. It can even lead to files being lost or destroyed, which will only further increase the time it costs to undo the damage the malware has done.

## What are good practices for developers to ensure safe downloads? (Library/ Best Good and Bad Practices, Library/ Community Research, Library/ Literature Study)

An application developer plays a crucial role in the safety surrounding file downloads. A developer can take a few steps to reduce the risk for their end users significantly.

### Implementing secure file transfer protocols

One of the most important steps is implementing secure file transfer protocols like the SSH File Transfer Protocol.
In computing, the SSH File Transfer Protocol (also known as Secure File Transfer Protocol or SFTP) is a network protocol that provides file access, file transfer, and file management over any reliable data stream. It was designed by the Internet Engineering Task Force (IETF) as an extension of the Secure Shell protocol (SSH) version 2.0 to provide secure file transfer capabilities. The IETF Internet Draft states that, even though this protocol is described in the context of the SSH-2 protocol, it could be used in a number of different applications, such as secure file transfer over Transport Layer Security (TLS) and transfer of management information in VPN applications.
This protocol assumes that it is run over a secure channel, such as SSH, that the server has already authenticated the client, and that the identity of the client user is available to the protocol. [(SSH File Transfer Protocol, 2023)](https://en.wikipedia.org/wiki/SSH_File_Transfer_Protocol)

### Performing file integrity checks

A file integrity check should be performed before a user downloads a file. This means the application will check if the file has been tampered with since uploading. If any potential compromises are found, the application should not allow users to download the file as it may have been tampered with.
 File integrity monitoring (FIM) refers to an IT security process and technology that tests and checks operating system (OS), database, and application software files to determine whether or not they have been tampered with or corrupted. FIM, which is a type of change auditing, verifies and validates these files by comparing the latest versions of them to a known, trusted “baseline.” If FIM detects that files have been altered, updated, or compromised, FIM can generate alerts to ensure further investigation, and if necessary, remediation, takes place. File integrity monitoring encompasses both reactive (forensic) auditing as well as proactive, rules-based active monitoring. [(File Integrity Monitoring Definition, n.d.)](https://www.beyondtrust.com/resources/glossary/file-integrity-monitoring)

### Implementing secure coding practices

Following secure coding practices is essential to minimise the risk of introducing vulnerabilities in the application’s software. Developers should stick to coding standards, use secure coding libraries, and employ techniques such as input validation, output encoding, and parameterised queries to mitigate common security vulnerabilities. If you want to read more about secure coding practices, head to [the Open Source Foundation for Application Security or OWASP](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/).

## What can users do to ensure download safety? (Library/ Best Good and Bad Practices, Library/ Community Research, Library/ Literature Study)

Of course, the responsibility for ensuring safe downloads isn’t all on the shoulder of the developers of an application or website. You can also take steps as a user to ensure you are safe while downloading files.

### Use trusted sources

Whenever possible, try to download your files from trusted websites. For example, download a Microsoft application from the Microsoft Store, not a third-party website. Your browser will also tell you about the security of a website, which you can check by ensuring that the website’s URL starts with https instead of http and that a closed lock appears next to the address bar.

### Use reliable security software

There are many applications out there that will help keep you safe by scanning files you download for harmful content. This will help ensure that you don’t download harmful files.

### Keep software up to date

Make sure you regularly update your operating system. Your operating system receives constant updates, most of which specifically patch out security issues. By ensuring you are always on the newest version, you can be sure your version has the most minor security risks currently available. 

## Example: Minecraft mods (Library/ Available Product Analysis, Field/ Observation)

Recently, a significant security issue surfaced within the Minecraft modding community. Mods are files that allow you to change a game, either by changing the behaviours of things already in the game or by adding entirely new stuff. Most mods get uploaded to CurseForge, where people can download them to add them to their game. One user had added harmful software to a mod file and uploaded it to CurseForge, where it managed to stay under the radar and not get flagged by the automatic checks that were in place. When someone downloaded this mod file, a virus would install itself on this individual’s computer and start infecting other .jar files. Since the mod this virus was attached to was pretty popular, this virus reached many players. Some players who downloaded this virus were in the modding community. When they continued working on their own mods and reuploaded them to CurseForge, the virus would have already infected the new mod to be reuploaded to CurseForge. This made the virus hard to eradicate as it could thus spread to other mods. This meant that until CurseForge could find a way to ensure the virus was no longer present in any of the mods on the site, there was no way to get rid of the virus entirely. Ultimately, CurseForge created more specific scanners that could find the virus and performed scans on their entire mod database, scanning thousands of files. All flagged files were removed from the site, and the situation finally calmed down. This example is just one of many, to show how easily a virus can spread from computer to computer without anyone knowing it exists in the first place. [(June 2023 - Infected mods detection tool, 2023)](https://support.curseforge.com/en/support/solutions/articles/9000228509-june-2023-infected-mods-detection-tool/)

## Conclusion

In conclusion, file download security is a shared responsibility between developers and users. While developers play a crucial role in implementing safeguards and best practices, users must also remain vigilant and take precautions to ensure their safety when downloading files. The potential risks and implications of compromised file downloads can be severe, as evidenced by real-world examples such as the recent incident in the Minecraft modding community.
Everyone needs to exercise caution and mindfulness in their online activities. Users should be wary of malicious attempts to trick them into downloading harmful files, and developers must prioritise secure coding practices and implement measures to protect against common security threats. By working together, developers and users can foster a safer digital environment.

## Bibliography

(n.d.). From Cambridge Dictionary: https://dictionary.cambridge.org/

Baker, K. (2023, April 17). Fileless Malware Explained. From Crowdstrike: https://www.crowdstrike.com/cybersecurity-101/malware/fileless-malware/

File Integrity Monitoring Definition. (n.d.). From Beyond Trust: https://www.beyondtrust.com/resources/glossary/file-integrity-monitoring

June 2023 - Infected mods detection tool. (2023, June 13). From CurseForge: https://support.curseforge.com/en/support/solutions/articles/9000228509-june-2023-infected-mods-detection-tool/

OWASP Secure Coding Practices. (n.d.). From OWASP: https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/

SSH File Transfer Protocol. (2023, May 25). From Wikipedia: https://en.wikipedia.org/wiki/SSH_File_Transfer_Protocol

What is a "Drive-By" Download? (n.d.). From McAfee: https://www.mcafee.com/learn/drive-by-download/#:~:text=A%20drive%2Dby%20download%20refers,and%20has%20a%20security%20flaw.

What Is a Zero-Day Exploit? (n.d.). From Trellix: https://www.trellix.com/en-us/security-awareness/cybersecurity/what-is-a-zero-day-exploit.html

What is spoofing? Spoofing definition. (n.d.). From MalwareBytes: https://www.malwarebytes.com/spoofing#:~:text=Spoofing%20is%20when%20someone%20or,steal%20data%2C%20or%20spread%20malware.

Yasar, K. (n.d.). man-in-the-middle attack (MitM). From TechTarget: https://www.techtarget.com/iotagenda/definition/man-in-the-middle-attack-MitM

