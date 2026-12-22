**Robots.txt**:
Most websites have a file called  robots.txt sitting at the root of the site. It is a polite note to search engines like Google, listing the pages the site owner would rather not have appear in search results.

# Insecure direct object references (IDOR) 
A type of access control vulnerability that arises when an application uses user-supplied input to access objects directly. The term IDOR was popularized by its appearance in the OWASP 2007 Top Ten.



Theory: IDOR stands for Insecure Direct Object Reference, which is a mouthful for a very simple idea. Websites keep your data in numbered slots, and they often put that number straight into the web address so the site knows which one to fetch. That number is the coat check ticket. It becomes an IDOR when the site fetches whatever number you ask for without ever checking whether it is yours. The number is sitting in the address bar, and you are allowed to type anything you like in there.

When a developer finds out their site has an IDOR, the tempting fix is to make the number harder to read. It does not work, and it is worth knowing why.

The first attempt is usually to disguise it. Instead of user_id=54, the site sends user_id=NTQ=, which certainly looks like it means something.
