## Authentication
It is very dangerous to store passwords in their raw form in a database. If any hacker gets access to you database they will be able to have full access to your users accounts. Passwords can be protected by using one way hashing/ or encryption so the actual password can not be seen or converted back into legible characters. Using this method requires the passwords being provided on login attempts to be encrypted as well. The application then can check to see if that encryptions or hashes match and either return a token allowing that user access or return invalid entry.  there are many way to make the passwords and hash more complex but most passwords are still prone to brute force types of attacks. There is something called SALT that is basically a string of characters to wrap these encrypted hashes in and then re encrypt them.

###### Hashing Protocols
* sha1
* sha256()
* bcrypt