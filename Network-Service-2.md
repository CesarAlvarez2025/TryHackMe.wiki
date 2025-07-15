![imagen](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.001.png)

# ` `***Task 1 - Get Connected***

Ready? Let's get going!

> No answer needed


***


# ***Task 2 - Understanding NFS***

Answer the questions below

What does NFS stand for?

> Network File System

What process allows an NFS client to interact with a remote directory as though it was a physical device?

>Mounting

What does NFS use to represent files and directories on the server?

>file handle

What protocol does NFS use to communicate between the server and client?

>RPC

What two pieces of user data does the NFS server take as parameters for controlling user permissions? Format: parameter 1 / parameter 2

>user id / group id

Can a Windows NFS server share files with a Linux client? (Y/N)

>Y

Can a Linux NFS server share files with a MacOS client? (Y/N)

>Y

What is the latest version of NFS? [released in 2016, but is still up to date as of 2020] This will require external research.

>4\.2

Run an nmap scan of your choice.

How many ports are open on the target machine?

>7

Which port contains the service we're looking to enumerate?

>2049

Now, use /usr/sbin/showmount -e [IP] to list the NFS shares, what is the name of the visible share?

>/home

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.002.png)

Time to mount the share to our local machine!

First, use "mkdir /tmp/mount" to create a directory on your machine to mount the share to. This is in the /tmp directory- so be aware that it will be removed on restart.

Then, use the mount command we broke down earlier to mount the NFS share to your local machine. Change directory to where you mounted the share- what is the name of the folder inside?

>Cappucino

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.003.png)

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.004.png)

Have a look inside this directory, look at the files. Looks like  we're inside a user's home directory...

>No answer needed

Interesting! Let's do a bit of research now, have a look through the folders. Which of these folders could contain keys that would give us remote access to the server?

>.ssh

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.005.png)

Which of these keys is most useful to us?

>id\_rsa

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.006.png)


Copy this file to a different location your local machine, and change the permissions to "600" using "chmod 600 [file]".

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.007.png)

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.008.png)

Assuming we were right about what type of directory this is, we can pretty easily work out the name of the user this key corresponds to.

Can we log into the machine using ssh -i <key-file> <username>@<ip> ? (Y/N)

>Y

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.009.png)


***


# ***Task 3 - Enumerating SMB***




***Conduct an nmap scan of your choosing, How many ports are open?***

>3

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.010.png)

***What ports is SMB running on? Provide the ports in ascending order.***

>139-445

***Let's get started with Enum4Linux, conduct a full basic enumeration. For starters,*** 

***what is the workgroup name?*** 

>Workgroup



![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.011.png)

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.012.png)



***What comes up as the name of the machine?***  

>POLOSMB



![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.013.png)

***What operating system version is running?***   

>6\.1



![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.014.png)

***What share sticks out as something we might want to investigate?***  

>Profiles



![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.015.png)


***


# ***Task 4 - Exploiting NFS***

***Answer the questions below***

***First, change directory to the mount point on your machine, where the NFS share should still be mounted, and then into the user's home directory.***

>No answer needed

***Download the bash executable to your Downloads directory. Then use "cp ~/Downloads/bash ." to copy the bash executable to the NFS share. The copied bash shell must be owned by a root user, you can set this using "sudo chown root bash"***

>No answer needed

***Now, we're going to add the SUID bit permission to the bash executable we just copied to the share using "sudo chmod +[permission] bash". What letter do we use to set the SUID bit set using chmod?***

>***S***

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.016.png)

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.017.png)

***Let's do a sanity check, let's check the permissions of the "bash" executable using "ls -la bash". What does the permission set look like? Make sure that it ends with -sr-x.***

>***-rwsr-sr-x***

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.018.png)


***Now, SSH into the machine as the user. List the directory to make sure the bash executable is there. Now, the moment of truth. Lets run it with "./bash -p". The -p persists the permissions, so that it can run as root with SUID- as otherwise bash will sometimes drop the permissions.***

>***No answer needed***

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.019.png)

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.020.png)

***Great! If all's gone well you should have a shell as root! What's the root flag?***

>***THM{nfs\_got\_pwned}***

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.021.png)


***



# ***Task 5 - Understanding SMTP***

***What does SMTP stand for?***

>***Simple Mail Transfer Protocol***

***What does SMTP handle the sending of? (answer in plural)***

>***emails***

***What is the first step in the SMTP process?***

>***SMTP handshake***

***What is the default SMTP port?***

>***25***

***Where does the SMTP server send the email if the recipient's server is not available?***

>***smtp queue***

***On what server does the Email ultimately end up on?***

>***POP/IMAP***

***Can a Linux machine run an SMTP server? (Y/N)***

>***Y***

***Can a Windows machine run an SMTP server? (Y/N)***

>***Y***



***



# ***Task 6 - Enumerating SMTP***

***First, lets run a port scan against the target machine, same as last time. What port is SMTP running on?***

>***25***

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.022.png)

***Okay, now we know what port we should be targeting, let's start up Metasploit. What command do we use to do this?***

***If you would like some more help or practice using Metasploit, TryHackMe has a module on Metasploit that you can check out here:***

***https://tryhackme.com/module/metasploit***

>***msfconsole***

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.023.png)

***Let's search for the module "smtp\_version", what's it's full module name?***

>***auxiliary/scanner/smtp/smtp\_version***

***Great, now- select the module and list the options. How do we do this?***

***Options***

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.024.png)

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.025.png)

***Have a look through the options, does everything seem correct? What is the option we need to set?***

>***RHOSTS***

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.026.png)


***Set that to the correct value for your target machine. Then run the exploit. What's the system mail name?***

>***polosmtp.home***

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.027.png)


***What Mail Transfer Agent (MTA) is running the SMTP server? This will require some external research.***

>***Postfix***

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.028.png)

***Good! We've now got a good amount of information on the target system to move onto the next stage. Let's search for the module "smtp\_enum", what's it's full module name?***

>***auxiliary/scanner/smtp/smtp\_enum***

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.029.png)


***We're going to be using the "top-usernames-shortlist.txt" wordlist from the Usernames subsection of seclists (/usr/share/wordlists/SecLists/Usernames if you have it installed).***

***Seclists is an amazing collection of wordlists. If you're running Kali or Parrot you can install seclists with: "sudo apt install seclists" Alternatively, you can download the repository from here.***

***What option do we need to set to the wordlist's path?***

>***USER\_FILE***

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.030.png)

***Once we've set this option, what is the other essential paramater we need to set?***

>***RHOSTS***

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.031.png)

***Now, run the exploit, this may take a few minutes, so grab a cup of tea, coffee, water. Keep yourself hydrated!***

>***No answer needed***

***Okay! Now that's finished, what username is returned?***

>***Administrator***

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.8186082e-54b1-4eaa-a955-57db961e8ab1.032.png)


***

 # _Task 7 - Exploiting SMTP_

What is the password of the user we found during our enumeration stage?
> alejandro

![1](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/1.jpg)
![2](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/2.jpg)

Great! Now, let's SSH into the server as the user, what is contents of smtp.txt
>THM{who_knew_email_servers_were_c00l?}

![3](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/3.jpg)
![4](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/4.jpg)

***

 # _Task 8 - Understanding MySQL_

What type of software is MySQL?
>relational database management system

What language is MySQL based on?
>SQL

What communication model does MySQL use?
>client-server

What is a common application of MySQL?
>back end database

What major social network uses MySQL as their back-end database? This will require further research.
>Facebook












***	




#  ***Task 9 - Enumerating MySQL***

As always, let's start out with a port scan, so we know what port the service we're trying to attack is running on. What port is MySQL using?





>3306

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.9f9c8a77-98f1-49cd-ba7e-e793dadf5711.001.png)

Good, now- we think we have a set of credentials. Let's double check that by manually connecting to the MySQL server. We can do this using the command "*mysql -h [IP] -u [username] -p*" 

>No answer needed





Okay, we know that our login credentials work. Lets quit out of this session with "exit" and launch up Metasploit.

>No answer needed

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.9f9c8a77-98f1-49cd-ba7e-e793dadf5711.002.png)





We're going to be using the "mysql\_sql" module.

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.9f9c8a77-98f1-49cd-ba7e-e793dadf5711.003.png)


Search for, select and list the options it needs. What three options do we need to set? (in descending order).

>PASSWORD/RHOSTS/USERNAME

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.9f9c8a77-98f1-49cd-ba7e-e793dadf5711.004.png)





Run the exploit. By default it will test with the "select version()" command, what result does this give you?

>8\.0.42-0ubuntu0.20.04.1

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.9f9c8a77-98f1-49cd-ba7e-e793dadf5711.005.png)





Great! We know that our exploit is landing as planned. Let's try to gain some more ambitious information. Change the "sql" option to "show databases". how many databases are returned?

>4

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.9f9c8a77-98f1-49cd-ba7e-e793dadf5711.006.png)


***


#  ***Task 10  –  Exploiting MySQL***

First, let's search for and select the "mysql\_schemadump" module. What's the module's full name?

auxiliary/scanner/mysql/mysql\_schemadump

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.9f9c8a77-98f1-49cd-ba7e-e793dadf5711.007.png)


Great! Now, you've done this a few times by now so I'll let you take it from here. Set the relevant options, run the exploit. What's the name of the last table that gets dumped?

>x$waits\_global\_by\_latency

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.9f9c8a77-98f1-49cd-ba7e-e793dadf5711.008.png)

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.9f9c8a77-98f1-49cd-ba7e-e793dadf5711.009.png)




Awesome, you have now dumped the tables, and column names of the whole database. But we can do one better... search for and select the "mysql\_hashdump" module. What's the module's full name?

>auxiliary/scanner/mysql/mysql\_hashdump

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.9f9c8a77-98f1-49cd-ba7e-e793dadf5711.010.png)

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.9f9c8a77-98f1-49cd-ba7e-e793dadf5711.011.png)

Again, I'll let you take it from here. Set the relevant options, run the exploit. What non-default user stands out to you?

>Carl

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.9f9c8a77-98f1-49cd-ba7e-e793dadf5711.012.png)

Another user! And we have their password hash. This could be very interesting. Copy the hash string in full, like: bob:\*HASH to a text file on your local machine called "hash.txt".

What is the user/hash combination string?

>carl:\*EA031893AA21444B170FC2162A56978B8CEECE18

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.9f9c8a77-98f1-49cd-ba7e-e793dadf5711.013.png)



Now, we need to crack the password! Let's try John the Ripper against it using: "john hash.txt" what is the password of the user we found?

>Doggie

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.9f9c8a77-98f1-49cd-ba7e-e793dadf5711.014.png)


Awesome. Password reuse is not only extremely dangerous, but extremely common. What are the chances that this user has reused their password for a different service?

What's the contents of MySQL.txt

>THM{congratulations\_you\_got\_the\_mySQL\_flag}
![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.9f9c8a77-98f1-49cd-ba7e-e793dadf5711.015.png)



![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.9f9c8a77-98f1-49cd-ba7e-e793dadf5711.016.png)

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.9f9c8a77-98f1-49cd-ba7e-e793dadf5711.017.png)











