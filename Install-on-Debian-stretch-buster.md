# Upgrade stretch to buster

`sudo apt-get update`  
`sudo apt-get upgrade`  
`sudo apt-get dist-upgrade`  
`sudo sed -i 's/stretch/buster/g' /etc/apt/sources.list`  
`sudo apt-get update`  
`sudo apt-get upgrade` (here if asked to install a new bootloader, accept. Also, when asked to keep local versions of config, keep them if using gcloud or something similar so there is no compatibility problems with cloud services)  
`sudo apt-get dist-upgrade`  
`sudo apt-get install libcurl4 gcc g++ cmake  libstxxl-dev libxml2-dev libsparsehash-dev libbz2-dev zlib1g-dev libzip-dev libgomp1 liblua5.2-dev pkg-config libgdal-dev libtbb-dev libexpat1-dev libicu-dev autotools-dev python-dev build-essential cmake git postgis libpq-dev postgresql-contrib postgresql-server-dev-10 curl clang libpqxx-dev libgsl-dev nodejs yarn`

# Install RVM before getting ruby

GPG often returns an error on debian. If that is the case, it is a DNS error most likely and can be fixed by pinging keys.gnupg.net and using the IP adress instead of the full url:  
`gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3`  
`\curl -sSL https://get.rvm.io | bash -s stable`  
`source ~/.rvm/scripts/rvm`

# Install boost

At the time of writing, 1.62 is the version available and is also the minimum version needed for TrRouting:  
`sudo apt-get install libboost-dev libboost-filesystem-dev libboost-thread-dev libboost-system-dev libboost-regex-dev libboost-program-options-dev libboost-iostreams-dev libboost-test-dev libboost-all-dev libjsoncpp-dev libmsgpack-dev libyaml-cpp-dev libncurses5-dev`

# Install osrm-backend

`git clone https://github.com/Project-OSRM/osrm-backend.git`  
`cd osrm-backend`  
`mkdir -p build`  
`cd build`  
`cmake .. -DCMAKE_BUILD_TYPE=Release`  
`cmake --build .`  
`sudo cmake --build . --target install`  
`cd ..`  
`cd ..`

# Install trRouting:

`git clone https://github.com/kaligrafy/trRouting`  
`cd trRouting`  
`make -f MakeFileCSA`