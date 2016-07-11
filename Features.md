# Features

The SISO application was created for a specific problem which many companies encounter, mainly how to transfer large amounts of files to securely to another organization or person. Most solutions, as proposed by other companies, are not ideal because they do not offer:

- Encryption (In memory)
- authentication
- Free usage
- Control over the system or application

These reasons were the main reason for the development of the SISO application. It is meant as an easy to use application which can be used to safely transfer files. It therefore offers the following features:

- In memory encryption
- Usage of strong encryption standards (bcrypt, AES-256-GCM)
- Authentication with brute-force protection
- Free to use
- Can be deployed to cloud services or hosted on own hardware
- Automatic removal
- Audit log

## Secure

The SISO application is developed with security in mind. The following actions are taking to ensure that the SISO application is secure:

- Undergone penetration tests
- Includes both intergration & security tests
- Uses [[Hakiri|https://hakiri.io/github/rkokkelk/siso/master]] for continues security tests of ruby and uses gems

It also contains the following features in order to increase the overall security of the SISO application.

### Input validation

The SISO application has strict input validation on all input which is defined by the user. The input validation itself is based upon very strict white-list which prevents any malicious or unwanted data to be entered within the application. Some of the information that undergoes input validation are:

- Repository title & description
- File names & sizes
- Audit logs

### Bruteforce protection

To prevent a malicious users from 'guessing' the password for a repository by trying numerous passwords, the SISO application contains brute-force protection. The application is currently configured to block any IP if it tries to authenticate 20 or more times in a 60 second time frame. 

### Cryptography

To prevent any sensitive information from being leaked, the SISO application contains use of strong cryptography standards which prevent any unwanted access. Any information stored within the application, either being repository titles and description or file content, is encrypted using the **AES-256-GCM** encryption standard. This standard does not only encrypts the content but also verifies if the encrypted content is not altered. 

To further decrease the chances that the file content are leaked, the SISO application ensures that every encryption step is performed before any data is saved to the harddrive. This assures that no sensitive information is stored anywhere on the system without being encrypted beforehand. This allows for the use of the SISO application on less trusted system such as cloud services. 

The password is not encrypted because this is inherently less secure. The password is therefore stored using the **bcrypt** hashing algorithm. Which is an algorithm which has been specifically designed to be a slow and very resource intensive which makes it a very secure algorithm to store passwords with. 

The encryption uses the password as the _master key_ for all the data related to a certain repository. Because using the password, as is, as a key is very insecure, the SISO application uses a key stretching algorithm named, **PBKDF2**. This algorithms ensures that the entire key-space is used for an encryption key. The current iteration round for the PBKDF2 is set to 20.000 rounds but will be configurable in the future. 

## Audit log

The SISO application contains an audit log of each repository which can be used to verify every action taken in that specific repository. It shows in general when a file was either downloaded, uploaded, deleted or when the repository was created or altered. The audit log itself is stored unencrypted because any administrator should have access to it, but it does not contain any sensitive information. No file contents or names are stored within the audit log, the only variable shown in the logs are the originating IP addresses so that it is clear to the users when someone remotely access the repository. The audit logs will be available for three months after the repository is deleted before it will also be deleted automatically.

## Automatic removal

The SISO application is meant solely as a transfer tool and not as a storage application. Therefore any repository, and included files, will be automatically deleted after a default of 1 month. This will ensure that the files are not stored for an extended period of time. 