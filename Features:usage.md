# Usage

The SISO application focuses around the use of *repositories*. This is a specific area where files can be uploaded and downloaded securely. Each repository contains a random URL which can be easily transmitted by email to any other user. Once access to the URL and password, anyone can access the specific repository and download and upload any file. This makes it great to use a single repository for an extended period of time and use it to safely transfer any sensitive document or file. 

**Note: a demo of the SISO application can be found [[Here|https://siso-demo.herokuapp.com/]].**

## General Usage

Using the SISO application consists of the following steps:

1. Go to the main URL of the SISO application, e.g. https://siso-demo.herokuapp.com/
  -  if the user connect from within the whitelisted IP range, the user will be redirected to the creation page
2. The user creates a new repositories and assigns a specific title
3. A new repository is created and a random password is generated which is saved by the user
4. The user sends the URL, by using email, to another contact. 
 - The URL will look similar as, https://siso-demo.herokuapp.com/6acf49d1408d764f14617849c3b2edbb
5. The user sends the password using a different method, possibly a text message
6. Both users now have access to the same repository which allows them both to upload and download files. 
7. The repository, and its contents, is automatically removed after 1 month. 