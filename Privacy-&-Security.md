All user data is stored in AWS servers. But, if it’s a problem for you, calm down! Everything is encrypted. Let’s list all services used and how they are configured.


## Services
* Database

  All pastebins needs to be stored somewhere, instead of using the local filesystem like others do, this program uses a PostgreSQL database. No one can reach this database, **public access is denied for everyone**. The database is also encrypted with AWS KMS (See: [AWS Key Management Service](https://aws.amazon.com/pt/kms/)). For data inside the database, everything is encrypted using [AES](https://pt.wikipedia.org/wiki/Advanced_Encryption_Standard) with a very strong key. This means that even AWS doesn't know what is stored in the database.

* Server

  The server is a small EC2 instance with the API and a nginx server running.

## Encryption
As already said, all user data is encrypted with AES algorithm, so nothing to worry about.


**But why am I talking about encryption, etc. in the first place?** Well, in the future, I will let the creation of pastes with passwords, than no one but you should access it.