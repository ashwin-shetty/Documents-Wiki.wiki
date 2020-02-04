#### How Kerberos works
1. Kerberos is  the native authentication protocol in Active Directory.It is used in windows server 
2. There are three parts in the process
	a. Client : Computer from which user tries to use a application
	b. Key distribution Center (KDC - Domain Controller) : In a active directory network it is active directory domain controller
	c. File Server or Application : Server which needs to be accessed.

3. In Kerberos there is no communication between resource and KDC. Client takes on the burden of authentication.
	
4. When client tries to login to system. Client constucts the authenticator a special package with date and time. Package is good only for certain amount so attacker cant capture, replayed and misuse the package. The portion of the package is unenrypted like username so KDC knows who is trying to access the server. User encrypts the package using his password as encryption key or shared secret (but doesnt transmit password) and sent to KDC.

5. KDC checks the text about what user claims to be by looks at its database and check what is the password and then descrpyt the authenticator. If it can dencrypt with the password then KDC knows the user.
	Then KDC creates TGT (Ticket granting ticket). TGT contains user information amd then KDC uses it's own key and encrypts the portion of the TGT and sends back to client.

6. Client stores the ticket in a special area of memory called "Kerberos Tray". It is a memory which cant be swapped to disk which always stays in memory.If computer crashes this information is not stored anywhere. Now client tries to talk to application server but it doesnt respond as the client doesnt have ticket. So Client sends TGT to KDC server asking for a ticket. 	

7. Now KDC decrypts the TGT with it's key checks the information . TGT is usually works for 8 hours by default and then gets destroyed and then renewed if it needs to be used for longer time then it revalidates itself. but it doesnt do always. . 
	Now KDC generates a Service ticket (ST) and encrypts it with application server password and sends to client
	
8. Client stores the password in kerberos tray. Now when client needs to talk to application server then it sends the service ticket(ST) to application server. 	

9. Application server then tries to decrypt the service ticket(ST) using it's password. if it is able to do so then it knows the service ticket has been created by KDC. The ticket will have information like user name and groups it is member of. Everytime when client needs to talk to application server it has send the ticket. As it doesnt store the ticket.

10. There is command line utility called Kerbtray. that let the user to check the kerberos tray in the computer. here you can see all ticket user has gathered


| Description | Link |
| --- | --- |
|Basics| https://dzone.com/articles/do-not-publish-configuring-tomcat-single-sign-on-w|
| Adding Centos to AD | https://www.linuxtechi.com/integrate-rhel7-centos7-windows-active-directory/ |
||https://www.thegeekstuff.com/2014/05/install-kerberos-server/|
|Kerberos and Docker|https://www.twistlock.com/2017/08/07/kerberos-work-docker|
||https://docs.centrify.com/Content/inst-depl/CoreOSServicesCentOSKerberos.htm|
|SSO with Kerberos|https://medium.com/@rakia/sso-with-spnego-and-kerberos-8794f8ad5162|
||https://www.itprotoday.com/active-directory/kerberos-active-directory|
