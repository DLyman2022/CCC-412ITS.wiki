* Hello! This page will show how to install the tools and other certain items that should need to be installed for the project (this was never properly updated, but shows the basic tools I started out with)
## Installing Lynis
General instructions can be found [here](https://www.kali.org/tools/lynis/).
> On Linux: (Only if necessary) 
```
Sudo apt install lynis
```
## Installing Wfuzz
[General Documentation](https://wfuzz.readthedocs.io/en/latest/) (with a lot of help):
> On Linux: (Only if not already present):
```
sudo apt install wfuzz
# OR 
pip install wfuzz 
# might need to also install pip or other dependencies-- but sudo apt install wfuzz should work just fine.
```
## Installing ffuf
[General Documentation](https://github.com/ffuf/ffuf)
```
go get -u github.com/ffuf/ffuf
```
* **NOTE**: You might have to install the go language by doing **sudo apt install golang**, only from there should the above code work
## Installing Dirsearch
[General Documentation](https://github.com/maurosoria/dirsearch)
```
(At least for Kali Linux-- others can be found with the documentation):
sudo apt-get install dirsearch 
```
## Installing Misc.
### Installing Apache Webserver 
* NOTE: This is increasingly basic-- nothing more than installing, starting, stopping, enabling. I will leave your configuration up to you. 
```
sudo apt update 
sudo apt install apache2
```
### Damn Vulnerable Web Application
* NOTE: THIS IS ONLY HERE FOR THOSE WHO WOULD LIKE TO GIVE IT A SHOT-- HAS NOT BEEN IMPLEMENTED IN THE PROJECT AT THIS POINT IN TIME.
>[Github Documentation/Instructions](https://github.com/digininja/DVWA)