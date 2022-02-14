This weeks Lab was Installing and configuring Docker for containers, Allowing us to host a containerized WordPress instance that was downloaded through docker and configured using a predefined config file. 

***

I first created a sudo user named 'super" the normal way I do on centos as I have documented, but found I have to use adduser to make a user that has a home directory on ubuntu.
I used https://netplan.io/examples/ guide for setting up my static IP assignment, and configured the hostname using the "hostname" command, and at the config in /etc/
Next I tested the network config using netplan test and accepted the configuration when it returned correct.

***

I then followed the guide at https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04 To install docker following only step 1 where we download and get the status running. 

***

After this I used "docker run hello-world" to check for and download the hello-world container and run it soo that it gave an output introducing docker and some info about it

***

I then followed step 1 of https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04 to install docker compose, followed by https://docs.docker.com/samples/wordpress/ to create the .yml file for the WordPress download and configuration. This .yml was made on my workstation.

***

To get the file from my workstation to the server, I first created a directory for the WordPress file in the home directory of the sudo user I created, I then installed putty on the mgmt01-abutt, this install's the scp command dependencies. I then navigated to the directory of the docker config file in windows and used the command: "scp docker-compose.yml super@10.0.5.12:/home/super/wordpress". When prompted I entered the users password and moved the file. From there I continued the WordPress guide outlined in the last step using that file.

***

Finally I logged onto the WordPress server from wks01-abutt from docker01-abutt:8000, configured the admin account and the dependencies, and then configured and posted the page. 

***

Final Thoughts: overall a pretty quick lab. Spent a lot of time getting the .yml file for the WordPress install moved as that was an interesting problem as I could not copy past. The other issue I had was PowerShell's ssh showing blank when opening .yml files and having to go to the Linux console to manually attempt to make the .yml before the solution I used. I liked the content and the idea on containers as a tool for IT professionals and deployment. 