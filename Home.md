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
Step 2. perlsetup.sh - In a terminal, navigate to your cloned instance of chartmaker
```
Enter: chmod +x perlsetup.sh
Then run the script: ./perlsetup.sh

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

# Installing Required apps/libraries on a docker image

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
Step 4. - Install all required programs as listed above, except gdal-bin **but include git**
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
Step 5. - clone the repository
```
cd home
clone https://github.com/n129bz/chartmaker.git
```
Step 6. (Optional) - install and use your favorite text editor (nano shown) and edit the settings.json file to select which chart(s) to process
```
apt install nano

nano /home/chartmaker/settings.json
```