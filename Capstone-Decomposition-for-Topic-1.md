## Mindmap
![image](https://user-images.githubusercontent.com/54783242/137408789-4008065f-7139-4a79-8814-7bd5e243232f.png)

This was made using Mindmap and can be found at [Web Application Pen Testing](https://app.mindmup.com/map/_free/2021/10/9dbf83502d4511ec97c3db59851d2975) on mindmap. 


***

### Outline (Notes)
* Web Application Pen Testing
	* Research
		* Tools/Techniques

			This is simply a category to split up a number of tools and techniques. Being able to distinguish the tool you are working with could make/break a report-- it's best to know what you're working with.
			* Vulnerability Scanner(s)

				These would be valuable to find vulnerabilities to exploit. Doesn't have to be a 'de facto' option, like nmap-- just here to scan for vulnerabilities for later exploitation/leverage.
				* Lynis

					Open-source security tool that does an extensive health scan-- it's a borderline vulnerability scanner for our OWN systems. Can be used more to support system hardening and see if the system is 'compliant'. It ca be used for penetration testing-- it has this flexibility for a reason! I would not use it as a standalone tool, however-- it is better paired with other tools.
					* Check system for vulnerable spots/check for vulnerabilities
						* Exploit if necessary/make note of it to see how it could be mitigated.

							If there is a high chance things could be exploited, make note of it and try to exploit it if you can.
						* If no exploits are present, find another system to run Lynis on until you have found something vulnerable.

							See where other exploits may be found by migrating to another system (or deploy a vulnerable system of your own if you need to)
					* Produce Report to analyze system

						This is detailed more in my Github, but I feel this would help the user understand what Lynis does by giving us an actual file to view/work with.
						* Add file to Github

							Either (A) Send the file to Github or (B) Create a new file and copy information from the file to give a more 'snug' version to actually look at. This isn't a necessity but I thought it would be helpful to do in this case.
			* 'Fuzzers'

				These type of programs are used to inject semi-random data into programs/stacks-- by inserting a keyword into a particular part of a URL... also given a wordlist... then it can brute force to find any number of things, such as hidden/not hidden directories, files, subdirectories/subdomains, and so on. Each tool can be used differently, this is just meant to distinguish what these tools are.
			* 'Brute Forcers'

				Just as one may try every possible password or character to find someone's password(s) or login(s), these tools have the sole purpose of brute-forcing information, whether it has the same focus as the 'Fuzzers'. All Fuzzers may not be brute forcing programs, but all tools of this variety will try to find if something exists so that Person A can exploit/report security loopholes in the system against Person B.
				* WFuzz

					This is a slightly less recent (but still modern) tool that is designed for brute forcing Web Applications. In its essence, WFUZZ is a brute forcer but also a 'Fuzzer', which means it will use the wordlists available to us to find if a certain subdomain or file or subdirectory exists.  If we specify the keyword FUZZ in the [http://www.website.com/FUZZ](http://www.website.com/FUZZ) location, we can see if (based on the payload) that we get a response from the server. Even responses like 400 (Bad Request), 403 (Forbidden) and 301/302 (Moved Permanently/Found Redirect) and 503 (Service Unavailable) are better than no response at all.
				* ffuf

					ffuf (or Fuzz Faster U Fool), like Wfuzz, works to use the FUZZ keyword to brute force particular parts of a URL. While it can generally be used to fuzz GET and POST data, it has great properties when it comes to finding hidden files, directories, and/or subdomains. ffuf is also a bit more recent and is written in the 'go' language, which processes things faster (in my experience) than Wfuzz.
				* dirsearch

					Dirsearch is a python based command-line website directory scanner that searches for... directories. This tool in particular can help look for subdirectories (whether hidden or not) and files (such as index.php) or /admin. It can be used against a number of web servers and provides quick (most times) results and optimal levels of output.
	* GitHub Work
		* Create Wiki

			Create CCC-410ITS Wiki-- extremely easy. Couldn't do the project without it.
		* Create Project Board

			Important usage to split up tasks (are they done? are they in progress? are there some you haven't started?)
		* Update GitHub

			Do this on a regular basis to show there is effort being put into it.
		* Create Documentation

			Will include things from Tool Scenarios to how should someone install A? B? What about C?
	* Infrastructure

		For the system to work, I am unsure exactly how complex the system needs to be, but I daresay that it might be useful to figure out if I would be using something along the lines of VMWare or VCenter, and exactly how vast the network needs to be. This is just the groundwork for what it should look like, at least at this point in time.
		* Networking/Configuration

			This is extremely crucial, but for the most part easy-- it's just going to take some time because it may take a bit to map which IPs are going where and why, and what rules need to be setup to maintain a connection amongst all (Active) machines.
			* Create Netplan

				This should be easy-- we are only working with three boxes after all.
		* Optional (For Now)
		* Virtual Machines

			The systems themselves aren't necessarily hard to set up-- although they might require a bit of work if doing so from scratch. VCenter would make things easier but nothing is exactly set in stone. For this reason alone, I cannot give descriptions for all of the nodes, but the ones that count.
			* VMWare/VCenter

				Hub for machines (Although, this could be changed to VMWare if needs be, which would add a bit more complexity, but nothing too crazy)
			* Deploy Machines

				This is especially important if the boxes are going to be VMWare (if they are local)-- it shouldn't be terribly hard but if the .iso files are not available, I will have to find these and install them myself.
			* Linux
				* Kali Linux
				* CentOS (7)
				* xUbuntu
* Create Test Scenarios

	This is just a task that requires me to create test scenarios to test the effectiveness of the tools/value of the tools.
	* Use Test Scenarios to evaluate effectiveness/show value

		This requires us to use the scenarios (trying to cap it @ 2 per tool (not including lynis) and evaluate effectiveness/value-- however a major constraint might be not having that many vulnerabilities to go around, and therefore it may be hard to actually show this right now.
* Firewalls
	* Vyos

		Could take a bit to set up (networking, configuring, making sure any rules that need to get set up do get setup... nothing substantial, but an unnetworked system is a messy system, and connectivity between machines is presumably horrid)
* Color Legend
	* GREEN
		* BRIGHT GREEN

			This should be a walk in the park! These are meant to be extremely menial/lightweight tasks-- some of the tools may already be present on the system-- so there isn't much to do!
		* Green-ish

			Not too hard but not too easy-- below light yellow in terms of difficulty, but should take a bit of time to complete
	* ORANGE

		Slightly difficult, might take a lot longer to actually do or show.
	* WHITE

		Showing overarching categories or just categories in general, nothing too special here!
	* LIGHT YELLOW

		Meant to show that things aren't too easy but not too difficult either-- requires some level of effort to complete or get used to.
	* BLUE
		* LIGHT BLUE

			If something is optional, it will use light blue to distinguish that it (at this point) is optional.
