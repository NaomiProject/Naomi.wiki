## This is how to make marytts server for your own use.

### Public tts server config is 4 procs @2.13ghz Xeon with 8GB of RAM.

1. Installed and updated ubuntu 16.04 server.
2. ```sudo add-apt-repository ppa:webupd8team/java -Y && apt update && apt install oracle-java8-installer unzip build-essential git -Y```
3. ```wget http://mary.dfki.de/download/5.1.2/marytts-installer-5.1.2.zip && unzip marytts-installer-5.1.2.zip```

### Now you should have a folder called marytts that you can cd into.

4. ```cd marytts```