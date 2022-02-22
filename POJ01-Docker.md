I started by choosing what docker service i was going to run, in this case i have set up Mongo, a powerful open source based document managing system for use in enterprise and consumer solutions. This program is designed to store large amounts of documents such as patient records and other personal information.

1. First I updated the docker system and followed the first step of the guide I linked below to install docker and its dependencies to the VM. 
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04 

2. I installed docker-compose as that is not in the original guide but is a dependency of this project.

3. From here i created a new directory in the home folder of root called "docker-mongo" and placed a new file called docker-compose.yml.
The following is the updated contents of the compose file with custom username and passwords specified:
version: '3.1'

services:

  mongo:
    image: mongo
    restart: always
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: trustu12

  mongo-express:
    image: mongo-express
    restart: always
    ports:
      - 8081:8081
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: admin
      ME_CONFIG_MONGODB_ADMINPASSWORD: trustu12
      ME_CONFIG_MONGODB_URL: mongodb://root:example@mongo:27017/

4. Finally I saved the compose, and ran it using docker-compose up -d.

After this I installed mongo client on the same device for the demo, from package "mongodb-org" and used commands found in the compose guide to test functionality and navigate the database.


