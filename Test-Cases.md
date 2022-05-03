## Test Cases 
This page is meant to document test cases and the resulting collection to form a ‘test scenario’. Realistically, test cases and test scenarios can be used interchangeably given the subject matter– although this may not be true for every subject. Three examples, which may or may not be included in my project, include:
* Checking the URL for sensitive data
* Checking for Directory Names 
* Check for elevation privileges (i.e, can you be elevated through users and other stages in the system?)

Below, you will find test scenarios/cases that I have used during this project, and have been developed for specific tools and/or all my available tools (Remember, these can apply to many tools, yet also specific tools, as well):

## Test Cases, and why they were chosen
* **Checking for Directory Names**
   * Realistically, we need reconnaissance if we want to know where we are looking for– I designed this especially to be used by a ‘fuzzer’ or brute-forcing tool so it could send a specific payload when checking for directories or files given the scenario at hand. We may– depending on the specification of options that we use on the tool such as ‘How far should it crawl? Should it stop at the first directory or keep going until it has indexed through each directory until it can do so no longer?’-- unintentionally find subdirectories or files that were hidden when doing this, or we may just discover all possible directories. 
* **Checking Usernames and Passwords**
   * Authentication is key– especially if you are running tasks related to web application penetration testing. By proxy of human error, we might find something like “admin : admin” or “admin : password” for username : password combinations–. The only crux here is that given this test, it is (1) Risky due to legal reasons (doing this for black hat activities is illegal), and (2) not destined to be 100% accurate due to false positives or false negatives (given SQL injection in the case of this test). 
* **Checking subdirectories/domains for a website without DNS records**
   * Finding subdirectories/subdomains is a key to getting access to more content if there is a lot to share. Most websites will have a lot of information to share, such as in the case of this test, yahoo.com. Using a fuzzer, the format looked like FUZZ.yahoo.com, where FUZZ could be FR, IE, UK, ID (France, Ireland, United Kingdom, Indonesia). An attacker/tester may find this valuable given the information I specified above.
* **Finding Subdirectories/Hidden Directories**
   * This, a close relative of the previous test case, focuses more on the subdirectories than finding any subdomains (TLD, such as fr.yahoo.com/yahoo.fr, for example). This one looks to check a certain directory for files and other directories– some of which may be hidden from plain view.  
### Other Test Cases
Some additional test cases to view can be found below:
* Checking Response to see if username and password are entered.
   * Steps include:
      * Find Login Page 
      * Enter Username
      * Enter Password
      * Sign in to see result (valid authentication or not) 
* Check all potential web points that can be exploited
   
* Check to see if directory traversal is possible
   
* Check for command injection exploitation
   
* Check for SQL Injection exploitation
   