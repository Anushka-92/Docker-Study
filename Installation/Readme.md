Using docker.io to install Docker on Ubuntu, which is a simplified process provided by the Ubuntu package repository.

Update the package database:

`sudo apt-get update`
Install Docker:

`sudo apt-get install docker.io`
Start the Docker service:

`sudo systemctl start docker`
Enable Docker to start at boot:

`sudo systemctl enable docker`
Check Docker version to verify installation:

`docker --version`

Manage Docker as a non-root user (optional but recommended):

Create the Docker group if it does not exist:

`sudo groupadd docker`
Check USER:

`echo $USER`
Add your user to the Docker group:

`sudo usermod -aG docker $USER`
How to delete a docker image?

`docker image rm <image_name>`

to delete it forcefully

`docker rmi -f <image_id>`