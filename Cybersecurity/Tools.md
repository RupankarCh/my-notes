# Directory Brute-Forcing
The technique of automatically requesting thousands of possible folder and file names from a wordlist against a web server to discover paths that aren't linked anywhere on the site's visible pages.

## Gobuster 
Brute forces with a wordlist To do its job, Gobuster needs two things:
- A target website
- A wordlist	

**Commands**:
```
gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt (discover hidden directories, files, or endpoints on the web server based on the wordlist)
gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt -x env (Bruteforces directories and `.env` files on `http://MACHINE_IP` using `common.txt` to find hidden paths or exposed environment config files.)
```
Breaking that down in simple terms:
gobuster dir - search for hidden folders and files
-u http://10.49.134.143 - here's the website to check
-w /usr/share/wordlists/dirb/common.txt - here's the list of names to 
-x env flag tells Gobuster to also try every name on the list with .env stuck on the end, like config.env or backup.env, settings files that many websites use behind the scenes to store things like database logins and admin passwords.

**Status code	What it means**
200	Found it, and it's open; this is a real page you can visit
301	Found it, but it redirects somewhere else; still worth a look
403	Found it, but it's locked. Interesting, but not somewhere we can get into today

