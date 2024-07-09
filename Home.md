Welcome to the chartmaker wiki!

# Installing Required apps/libraries on a linux machine or WSL (ubuntu)  

## Install list: sqlite3, python3, Nodejs + npm, Perl, cpanminus, pngquant, imagemagick, curl, unzip, build-essential, libgdal-dev, and GDAL v3.6.2 (minimum)

Note: Most linux machines have Perl installed by default

Step 1. Apt Install
```
sudo \   
  apt install -y \   
     sqlite3 \   
     pngquant \        
     imagemagick \         
     curl \         
     unzip \         
     build-essential \    
     libgdal-dev \   
     cpanminus \   
     gdal-bin    
```

Step 2. - Install node and npm **NOTE: USE OF NVM HIGHLY RECOMMENDED as it will install both node and npm**
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash

After this is done, there will be an export statement generated in the terminal, 
copy and paste it back into the prompt and hit enter, then:

nvm install --lts
nvm use --lts
```

Step 3. - Clone the repository (shown as cloned from the /home/user folder
```
cd /home/userid
git clone https://github.com/n129bz/chartmaker.git
```
Step 3. Set execute permissions on perlsetup.sh - In a terminal, navigate to your cloned instance of chartmaker
```
cd /home/userid/chartmaker
chmod +x perlsetup.sh
```
Step 4. - Run the script
```
./perlsetup.sh

*Note: This will install the following Perl utilities: 
strict
warnings
autodie
Carp
Modern::Perl
Params::Validate
File::Slurp
File::Copy
```

# Installing on a docker image

Step 1. - Pull an official osgeo/gdal docker image
```
docker pull osgeo/gdal:ubuntu-small-3.6.3
```  
Step 2. - get the Image ID
```
docker images

Make note of the 12 character Image ID as listed for the osgeo/gdal image
```
Step 3. - Launch a container that uses this image in an interactive terminal
```
docker run -it <imageid>
```
Step 4. - Install all required programs **except gdal-bin** (since we're using their official image) **but include git**
```
apt install -y \   
     sqlite3 \   
     pngquant \        
     imagemagick \         
     curl \         
     unzip \         
     build-essential \    
     libgdal-dev \   
     cpanminus \   
     git
```

Step 5. - install node and npm **NOTE: USE OF NVM HIGHLY RECOMMENDED as it will install both node and npm**
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash

After this is done, there will be an export statement generated in the terminal, 
copy and paste it back into the prompt and hit enter, then:

nvm install --lts
nvm use --lts
```
Step 6. - clone the repository - **Note that there is no **_/home/userid_** folder in a docker container, so clone chartmaker into the /home folder**
```
cd /home
git clone https://github.com/n129bz/chartmaker.git
```
Step 7. (Optional) - install and use your favorite text editor (nano shown) and edit the settings.json file to select which chart(s) to process
```
apt install nano

nano /home/chartmaker/settings.json
```

Step 8. **MOST IMPORTANT STEP** - commit the docker container **to persist it as a new image**   
NOTE: See https://ktomk.github.io/pipelines/doc/DOCKER-NAME-TAG.html
```
Enter docker ps -a to list all containers. Make note of the container
being used and copy the container ID (not an image ID) and enter:

docker commit <containerid> <your desired image name>
```

Step 9. After committing the new container, get the new image id:
```
docker images
```

Step 10. Run the application in a new container
```
docker run -it <new image id>

When the terminal prompt is ready, 
cd /home/chartmaker
node make
```

Optional Step 11. If you want to save this new image as an archive file, open a new terminal and enter:
NOTE: See https://docs.docker.com/reference/cli/docker/image/save/
```
NOTE: docker will save the file as a .tar archive
docker save -o <your file name>.tar <new image id> 

TO LOAD saved your image archive directly into docker,
docker load --input <your saved image archive name>.tar
```

