### Tool Scenario(s)
> The plan is to give at least 2 scenarios to test per tool (Lynis withstanding)
> Additionally, some stuff may require 'extras'. This is another way of saying that, for example, if you need a wordlist that is not from the default systems, I will show how to obtain it.

***

## Wfuzz
> All general documentation, for specific questions on how to use certain options and arguments and so on, can be found at [Github_Documentation](https://github.com/xmendez/wfuzz) or [Other Documentation](https://wfuzz.readthedocs.io/en/latest/).

> Test Scenario 1: **Checking For Directory Names (http://www.(website).(.com/.edu/etc)/(some_subdomain)** 
  - WFUZZ is a brute forcer, which means it will use the wordlists available to us to find if a certain subdomain exists if we specify the keyword _FUZZ_ in the http://www.website.com/FUZZ location, we can see if (based on the payload) that we get a response from the server. Even responses like 400 (Bad Request), 403 (Forbidden) and 301/302 (Moved Permanently/Found Redirect) and 503 (Service Unavailable) are better than no response at all.
* Below is the syntax used + the outcome (in a file)
> Syntax: 
```
wfuzz -c -f /home/kali/ok_cgi_vulnweb.txt,raw -w /usr/share/wordlists/wfuzz/vulns/cgis.txt --sc 200 http://testphp.vulnweb.com/FUZZ

# -c colors the output (making results clearer, namely when noticing 200 is green-- easier to look at)
# -f writes out to the file in /home/kali under the ok_cgi_vulnweb.txt using the ,raw to determine format (raw just means that the output we have from this test goes to that file just as we would see it on the screen during the test.
# -w determines the wordlist, while --sc shows the results only for status codes we ask for (in this case, --sc 200 is for status code 200)
```
  
* Output/Outcome: [Outcome for vulnweb](https://github.com/DLyman2022/CCC-410ITS/blob/main/ok_cgi_vulnweb.txt)
- The outcome is the result of the command above (denoted by syntax), and is the result of using the cgi.txt wordlist provided by wfuzz (wfuzz, by default, has a wordlist under /usr/share/wordlist/wfuzz)
- Refer to the **#** comments above or review the documentation for further understanding, otherwise wfuzz is doing its job for what we are looking for (Subdirectories, some of which may be hidden) 
 
> Test Scenario 2: **Checking Username and Passwords**
- This was run against http://baidu.com with outcome(s)/output, with the syntax as well.
> Syntax: 
```
wfuzz -c -f /home/kali/ok_baidu-sql.txt,raw -w /usr/share/wordlists/wfuzz/Injections/SQL.txt --sc 200 -d 'username=admin&password=FUZZ' http://baidu.com

#-f writes out to the file located /home/(user)/ok_baidu-sql.txt,raw (raw specifying how it is printed out-- #json would print it in a json format, html in html, and so on)
# --sc will show code for specific characters/words/lines, such as the response code we would hope to find (200)
# -d uses post data (such as above) to specify what we are looking for, and -w is used to specify wordlists (such as above)
```
* Output/Outcome: [Outcome for baidu.com](https://github.com/DLyman2022/CCC-410ITS/blob/main/ok_baidu-sql.txt)

## FFUF
- ffuf (or Fuzz Faster U Fool), like Wfuzz, works to use the FUZZ keyword to brute force particular parts of a URL. While it can generally be used to fuzz GET and POST data, it has great properties when it comes to finding hidden files, directories, and/or subdomains. ffuf is also a bit more recent and is written in the 'go' language, which processes things faster (in my experience) than Wfuzz.
> Test Scenario 1: **CHECKING SUBDIRECTORIES FOR YAHOO WITHOUT DNS RECORDS**
* Syntax: 
```
ffuf -c -w ~/Desktop/SecLists/Discovery/DNS/subdomains-top1million-5000.txt  -mc 200 -u http://yahoo.com -H "HOST: FUZZ.yahoo.com" -of md  -o /home/kali/yahoo-subdom2.txt

# Like Wfuzz, -c and -w act the same, but -mc matches the codes (status codes like 200, 404, 400, 302, etc). 
# -u still defines the URL while -H denotes a header (HOST: FUZZ.yahoo.com for example)
# -of sets the file format and -o /dir/to/file/somethingsomething.txt writes the output file-- instead of 
# copying all information, only the matches results go here (much easier to read).
```
Output (in file form):
[Output for FUZZ.yahoo.com](https://github.com/DLyman2022/CCC-410ITS/blob/main/yahoo-subdom2.txt)

- This file shows, based on the syntax (using ffuf) the outcome of the syntax/command ran.
- Firstly, by running **ffuf -c**, I have added color to the output (200 would be green, so if your search hits-- you would want to see this!). As it did in wfuzz, -w serves as a way to allow users to use a wordlist (you can find, in Kali Linux, a wordlist for Wfuzz that you _can_ use for ffuf as well, under /usr/share/wordlists/wfuzz/). You may also choose one from the internet-- say from Github. For this particular test, I used SecLists.

### Obtaining SecLists wordlist
* For this, you are going to run **sudo git clone https://github.com/danielmiessler/SecLists.git**, which (one cloned) will appear in whichever directory you ran the command into (such as I have in the command above). Follow similar steps when trying to access it.
* It would be more or less a regurgitation of information if I continued discussing what each option does (as I have done it with the syntax). I just thought adding how I obtained this wordlist would be useful for further replication. 


(In the interest of time, I will only have one test until I have more time to work with FFUF)
> Test Scenario 2:
* Syntax:
```

```

Output (in file form):

## Dirsearch
> Test Scenario #1: Working with dirsearch, running against http://testphp.vulnweb.com
> In other words, this is meant to run to find hidden/ not-so-hidden subdirectories for the vulnweb site that are of interest.
* Syntax: 
```
dirsearch -u http://testphp.vulnweb.com  -i 200 -o /home/kali/vulnweb_brute.txt --format plain
# -u refers to the URL
# -i refers to including the status codes. For example, **-i 200** would only include results with that particular status code, whereas **-i 404** would only include results that have the status code of 404.
# -o /path/of/file.txt refers to the file that the results will be output to (denoted by -o). If it was -o /home/kali/bruteforce.txt, you would find the bruteforce.txt in the /home/kali directory.
# --format is a bit self-explanatory, but it allows you to choose the format in which the file is output (md, simple, plain, csv, XML, and json being available for this particular distribution of dirsearch)
```

Output (in file form):
[Output for testphp.vulnweb.com(dirsearch)](https://github.com/DLyman2022/CCC-410ITS/blob/main/vulnweb_brute.txt)
- Given the syntax, what I have done here is ran the dirsearch command against the URL (-u) of http://testphp.vulnweb.com. From there instead of collecting all information from a basic command (like **dirsearch -u http://testphp.vulnweb.com**), I use -i to only use the results with the Status Code of 200 (-i 200), before outputting the results (-o) to a specific directory (/home/kali/) under a specific name (vulnweb_brute.txt) in a plain format, so that it is legible/able to be comprehended. 

> Test Scenario 2:
* Syntax
```
dirsearch -u 10.0.0.221 -o /home/kali/basic-dirsearch.txt --format plain

# -u specifies URL (whether an IP or not-- will default to http://(IPaddress)
# -o outputs to file in directory specified by user (given a specific name)
# --format refers to what format the information will be written out to. 
```

Output (in file format):
[Results for basic-dirsearch.txt](https://github.com/DLyman2022/CCC-410ITS/blob/main/basic-dirsearch.txt)
* This was meant to be more of a... basic search against an apache server I booted up on my Ubuntu box (Xubuntu). The only thing different about this compared to all the other ones is that this is meant to not just show status codes of 200 (this would be an _incredibly_ boring file if that was the case), this shows all possible status codes. 
* I want to reiterate that while status codes of 200 are **excellent**, that status codes of 403 (or just not 404 status codes in general), at least give us a notice that it exists but it may require elevation or credentials to access. 

## Lynis 
- Lynis itself is an open-source security tool that helps audit systems (primarily Linux-based, such as the Kali box I have deployed).
- This one, unlike the other tools, is less useful when it comes to actively break into a system-- but it provides great utility for system hardening (depending on your system, of course!) 

* There are plenty of ways that you can do this, but the syntax I used:
- Syntax: 
```

# This was what I used to run the audit
lynis audit system
#(you may also run lynis --pentest, as well)
lynis audit system | ansi2html -l > localreport.html

### To install ansi2html (on Kali Linux)
sudo apt install kbtin

# This was what I used to create a .HTML of the file, which I had to convert from HTML to Text to be legible in a file format 
```
The output of the test/Example of what the test would look like (from start to finish): 
[locallynisrep.html](https://github.com/DLyman2022/CCC-410ITS/blob/main/locallynisrep.html)