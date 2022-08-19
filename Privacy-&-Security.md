All user data is stored in AWS servers. Let’s list all services used and how they are configured.


## Services
* Database  
  All pastebins needs to be stored somewhere, instead of using the local filesystem like others do, this program uses a PostgreSQL database. No one can reach this database, **public access is denied for everyone**. The database is also encrypted with AWS KMS (See: [AWS Key Management Service](https://aws.amazon.com/pt/kms/)). For data inside the database, all pastes is encrypted using [AES](https://pt.wikipedia.org/wiki/Advanced_Encryption_Standard) with a very strong key. This means that even AWS doesn't know what is stored in the database.

* Server  
  The server is a small EC2 instance with the API and a nginx server running.  
  *TODO*: show how the server is set up.

## Encryption
As already said, all user data is encrypted with AES algorithm, so nothing to worry about.

---

* **But why am I talking about encryption, etc. in the first place?**  
    *Awnser:* In the future, I will add the feature to create pastebins with passwords, so that only those with the password will be able to see it.