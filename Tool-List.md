## Tools
* Less descriptive list can be found [here](https://github.com/DLyman2022/CCC-410ITS/issues/3), but note that it is the original list, not the current list.

***

1) WFuzz ([located here](https://github.com/xmendez/wfuzz))
* Despite appearing as nothing more web content scanner, it can be used in a variety of ways. The way we want to use it, of course, is more for the Web Application Pentesting application. Generally, it will be used to find and exploit web application vulnerabilities for the service. It provides value for security assessments (for web applications), and the documentation for this tool can be found at this [link](https://wfuzz.readthedocs.io/en/latest/), with the latest release being available [here](https://github.com/xmendez/wfuzz/releases/tag/v3.1.0).

2) Although, I could use a slightly more updated version called ([ffuf](https://github.com/ffuf/ffuf))
* This tool in particular is capable of Virtual Host Discovery, while also being able to 'fuzz' (finding implementation bugs with malformed/semi-malformed data injection, as per [OWASP](https://owasp.org/www-community/Fuzzing)) either POST data/a GET Parameter, alongside many other possiblities listed in the github.

3) Dirsearch (Although this is more of a web path scanner, to an extent I could use dirbuster, too)
[Dirsearch can be found here](https://github.com/maurosoria/dirsearch).
* This would be more for brute forcing directories/files in webserves, so I don't know if it qualifies as much as it could for this particular capstone, but it will require at least Python 3.7 or higher. I think this could be useful in particular situations, but perhaps it may unsuitable for this project. Would likely be one of at least two systems for reconnaissance. 

4) Lynis [Found here](https://tools.kali.org/vulnerability-analysis/lynis)
* This could be used more to harden the system depending on the system we are working with-- it could help patch holes where there are holes so that the system can be hardened. While likely an unnecessary tool for this project, I think it can provide value for defense on the system once we are actually on that system. This may be an afterthought, but a good tool to use to help harden the system if needs be. 

5) Shodan -- More for vulnerability scanning than anything. 
   - [For CLI](https://cli.shodan.io/)
   - [Shodan Website](https://www.shodan.io/)
* Honestly, this is more for recon to see vulnerabilities, so it more-or-less acts as a vulnerability scanner, although it may be completely unnecessary overall, or at least in the early stages of this project. Other services could be used, but this is what I have to work with at this point.

NOTE: The following write-ups come from Sprint 2 Outcomes, when I looked at adding some new tools that _weren't_ fuzzers. Fuzzers can be great, but are only applicable for so long. A bit of variety is necessary!

6) Karkinos (found [here](https://github.com/helich0pper/Karkinos)
* Karkinos boasts a lot of different features, while brandishing the abilities of Encoding and Decoding characters, as well as the Encryption and Decryption of any text or files, it also can crack and generate hashes. It is a lightweight tool, but it does a lot! It also has 3 modules that it can use, as well... those, of course, being Reverse Shell Handling, Directory and File Busting, and Port Scanning-- but more will come when the tool receives updates. For the most part, the other tools are generally just fuzzing tools with the exception of Dirsearch-- which itself is not a bad tool but definitely has been around for a while.
I will work more with this tool later on in the week, but it definitely provides optimal value to my project-- I will have to add it into the test cases and working with certain scenario, like I had done with other tools previously. Seems like this one could be fun! It's still rough around the edges (only about ~2 years old from what I can see), but can definitely provide some value!

7) Sifter (found [here](https://github.com/whiterabb17/sifter)
* Sifter acts as a fully stocked Operation Center-- at least that is what it promises! It is made up of over 80 different tools from a range of categories. For example, it has at least 20 different menus for a user to traverse, ranging from Network Scanners to Website Exploiters, which has tools that we have used before (nmap, for example), and some that may have never been used (such as, in my case, TigerShark). The only issue I have noticed with this tool, at least at this point, is that some of the tools that it links may not have active pages and may require a google search to find the exact pages. TigerShark, for example, does not link properly from the GitHub page above-- this is the page I was able to find it at: https://github.com/si452772/TigerShark. Regardless, it does provide a lot of value and will more-or-less require the Kali box for this particular tool to be successful. It does take a bit of work to install, but shouldn't provide too much of a hassle. There is no way for me to show everything this tool has to offer, but when it is completely installed, I should be able to show off a couple of the features!

8) Commix (found [here](https://github.com/commixproject/commix) or [here ](https://www.kali.org/tools/commix/)
* Whether this one gets looked at from: https://commixproject.com/ or the link(s) above (courtesy of GitHub user: https://github.com/stasinopoulos), there is much to be desired. It seems to have developed recently, but thankfully the nature of this open-sourced penetration testing tool can hold its own weight! This tool, to my knowledge, focuses solely on the exploitation of Command Injection (hence the Comm[and] [I]njection E[x]ploiter name), and by running it as it was meant to be intended, it should be viable for finding bugs, vulnerabilities, and any possible errors that a website/web application has to offer. The only issue I can see with this is that it will take a bit of time to understand exactly the best way to run it-- it seems that any parameters or strings might have to be very specific, or else the program may not run correctly. This is likely only limited by how the strings or parameters get passed-- but like the other two tools, will see some action in at least the next week.

9) Sn1per (found [here](https://github.com/1N3/Sn1per) (Will need to add to references)
* Sn1per, which is a bit older but no less useful than any tool I have come in contact with, provides value as an Attack Surface Management platform. I understand that it might be late to add tools, but this is a tool that I _might_ be able to implement due to being able to use for:
   * Attack Surface Discovery
   * Penetration Testing purposes
   * Visual Recon
   * IT Asset Inventory
   * Red Team
   * Notepad
   * Vulnerability Management 
   * Web Application Scans 
   * and so on...

It provides plenty of value due to all of its overall features, and while I feel I may not be doing the tool any justice here-- it is a valuable piece. My only concern is that I would just be unsure if it has as much of a place in this project as I am making it out to be-- it may have a lot of value or meager value-- but that is to be determined. 