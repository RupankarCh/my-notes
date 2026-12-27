<img width="1800" height="2007" alt="678ecc92c80aa206339f0f23-1795443461218" src="https://github.com/user-attachments/assets/fb065c2c-ecff-4444-8b7b-b3d864972efb" />



**Robots.txt**:
Most websites have a file called  robots.txt sitting at the root of the site. It is a polite note to search engines like Google, listing the pages the site owner would rather not have appear in search results.

# Insecure direct object references (IDOR) 
A type of access control vulnerability that arises when an application uses user-supplied input to access objects directly. The term IDOR was popularized by its appearance in the OWASP 2007 Top Ten.



Theory: IDOR stands for Insecure Direct Object Reference, which is a mouthful for a very simple idea. Websites keep your data in numbered slots, and they often put that number straight into the web address so the site knows which one to fetch. That number is the coat check ticket. It becomes an IDOR when the site fetches whatever number you ask for without ever checking whether it is yours. The number is sitting in the address bar, and you are allowed to type anything you like in there.

When a developer finds out their site has an IDOR, the tempting fix is to make the number harder to read. It does not work, and it is worth knowing why.

The first attempt is usually to disguise it. Instead of user_id=54, the site sends user_id=NTQ=, which certainly looks like it means something.

# SQL Injection:
Most web apps store their data (usernames, passwords, account balances) inside a database. To talk to that database, they use a language called SQL (Structured Query Language).
When you log in, the application usually takes what you typed and drops it straight into a SQL query. A typical login check looks something like this:

SELECT * FROM users WHERE username = 'mcskidy' AND password = 'letmein';
If the database finds a matching row, you're in. Simple enough.

Our input rewrites it into this:

SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';

Piece by piece, here's what we've done:

    username = '': the opening ' we typed closes off the username early, leaving it empty.
    OR 1=1: the important bit. 1=1 is always true (a tautology), and joining it with OR makes the whole condition true regardless of the username or password.
    -- ' AND password = '': the -- starts a SQL comment, so the database throws away everything after it, the password check included.

Prevention:
parameterised queries

Authentication Bypass Methods:
- Default or weak credentials: leftover accounts like admin / admin that nobody ever got around to changing.
- Logic flaws: browsing straight to a page that forgets to check whether you logged in, or tampering with a value like isAdmin=false on its way to the server.
- Session and token tricks: guessing, replaying, or forging the cookie or token the app uses to remember who you are.
- SQL injection: feeding the login form input that rewrites the database query behind it, so the query approves you anyway. This is our focus today.


# Race Condition:
A race condition (or race hazard) happens when a system's behavior or output depends on the timing or order of uncontrollable events

<img width="513" height="300" alt="Screenshot 2026-12-12 225617" src="https://github.com/user-attachments/assets/d08b3cbc-c811-485a-b8a1-dc25a5410748" />
