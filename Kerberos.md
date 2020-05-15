### Introduction
Kerberos is  the native authentication protocol in Windows Active Directory.
 
There are three parts in the process

1. Client : Computer from which user tries to use a application
2. Key distribution Center (KDC - Domain Controller) : In a active directory network it is active directory domain controller
3.  File Server or Application : Server (like Tomcat) which needs to be accessed.

### How Kerberos works	
#### 1. Client Logins to System
1. The client tries to log in to the system (computer). The client constructs the authenticator (a special package) with date and time (Package is good only for a certain amount so attacker cant capture, replayed and misuse the package). The portion of the package is unencrypted like username so KDC knows who is trying to access the server. User encrypts the package using his password as an encryption key or shared secret (but doesn't transmit password) and sent to KDC.

2.  KDC checks the text containing the username and searches its database. If user is available then gets his password and decrypts the partially encrypted package. if this process is successful then KDC creates TGT(Ticket Granting Ticket) and sends it back to the client.

     TGT is a package containing user information that is encrypted by KDC using its private key (Not user's password).TGT is usually working for 8 hours by default and then gets destroyed and then renewed if it needs to be used for a longer time then it re-validates itself but it doesn't do always.

3. Client stores TGT in a special area of memory called Kerberos Tray. 
The aforementioned memory cant be swapped to disk so information is lost when the computer crashes.  

#### 2. Client Communicates to Application Server 
1. Client tries communicate with application server it doesn't respond as the client doesn't have service ticket(ST).

2. Client sends TGT to KDC server asking for a service ticket for the application server. 	

3. KDC decrypts the TGT and validates the information then generates a Service ticket (ST) and encrypts it with application server password and sends to client.
	
4. Client stores the Service Ticket(ST) in kerberos tray and communicates with Application server using ST.

5. Application server decrypts the service ticket(ST) using it's password. The ticket will have information like user name and group information of the user and then authenticates the user for that session.
Application server doesn't store ST of the clients so in every new connection client needs to send ST.

#### 3. Debugging
1. There is command line utility called Kerbtray. that let the user to check the kerberos tray in the computer. It has list of tickets generated for the user.


| Description | Link |
| --- | --- |
|Basics| https://dzone.com/articles/do-not-publish-configuring-tomcat-single-sign-on-w|
|Setup|http://www.ostering.com/blog/2015/11/20/configuring-tomcat-single-sign-on-with-spnego-kerberos--ldap/|
| Adding Centos to AD | https://www.linuxtechi.com/integrate-rhel7-centos7-windows-active-directory/ |
||https://www.thegeekstuff.com/2014/05/install-kerberos-server/|
|Kerberos and Docker|https://www.twistlock.com/2017/08/07/kerberos-work-docker|
||https://docs.centrify.com/Content/inst-depl/CoreOSServicesCentOSKerberos.htm|
|SSO with Kerberos|https://medium.com/@rakia/sso-with-spnego-and-kerberos-8794f8ad5162|
||https://www.itprotoday.com/active-directory/kerberos-active-directory|
|Key Tab|https://social.technet.microsoft.com/wiki/contents/articles/36470.active-directory-using-kerberos-keytabs-to-integrate-non-windows-systems.aspx |
|Tomcat AD| https://tomcat.apache.org/tomcat-7.0-doc/windows-auth-howto.html|
||https://stackoverflow.com/questions/49412365/tomcat-8-spnego-single-sign-on-not-working|
|Client Browser Configuration|https://www.netiq.com/documentation/cloudaccess-2-2/install_config/data/end_user_kerberos.html |
