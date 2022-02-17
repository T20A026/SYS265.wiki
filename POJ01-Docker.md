I started by installing docker by following the instructions for installation (step 1)at: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04 

***

Next I decided on Vault as a docker project, which is a secure "secret" storage docker. 
I then ran the following:
sudo git clone https://gitlab.com/kawsark/vault-agent-docker
cd vault-agent-docker
sudo vi vault-agent-docker.yml

***

In the docker-compose file, I changed the default port configurations and process name for security as defaults are never a good idea for a high-risk app. 
Then I ran:
docker-compose up