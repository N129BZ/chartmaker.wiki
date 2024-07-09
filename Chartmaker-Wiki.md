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
Step 2. - Clone the repository (shown as cloned from the /home/user folder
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

Step 1. - Pull an official osgeo/gdal docker image (only tested with ubuntu-full)
```
Enter: docker pull osgeo/gdal:ubuntu-full-3.9.1
```  
Step 2. - get the Image ID
```
Enter: docker images

Make note of the 12 character Image ID as listed for the osgeo/gdal image
```
Step 3. - Launch a container of this image in an interactive terminal, giving it a readable container name
```
Enter: docker run -it <imageid> chartmaker
```
Step 4. - Install all required programs as listed above, except gdal-bin (since we're using their official image) **but include git**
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
Step 5. - clone the repository - **Note that there is no **_/home/userid_** folder in a docker container, so I just cloned into the /home folder**
```
cd /home
clone https://github.com/n129bz/chartmaker.git
```
Step 6. (Optional) - install and use your favorite text editor (nano shown) and edit the settings.json file to select which chart(s) to process
```
apt install nano

nano /home/chartmaker/settings.json
```

Step 6. **MOST IMPORTANT STEP** - commit the docker container to persist it as a new image
```
Enter docker ps -a to list all containers. Make note of the container you're using and copy the container ID (not an image ID)
docker commit <containerid> <my useful descriptor>/chartmaker
```

Step 7. After committing the new container, get the new image id:
```
docker images
```

Step 8. If you want to save this new container as a file:
```
docker save <imageid> chartmaker.vX.X.tar
```