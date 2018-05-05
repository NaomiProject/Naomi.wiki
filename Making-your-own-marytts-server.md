## This is how to make a marytts server for your own use.

### Public tts server config is 4 procs @2.13ghz Xeon with 8GB of RAM.

It is currently only using about 3GB with all languages loaded.

I am guessing you can get away with 2gb if your only loading a couple of the voice types.

1. Installed and updated ubuntu 16.04 server.
2. Add webupd8t repo for easy Java install. ```sudo add-apt-repository ppa:webupd8team/java -Y``` 
3. Update apt list. ```apt update```
4. Insall Java8,unzip,(build-essential,and git) <-Optional. ```apt install oracle-java8-installer unzip build-essential git -Y```
5. Drop root ```exit```
6. Get Marytts installer ```wget http://mary.dfki.de/download/5.1.2/marytts-installer-5.1.2.zip```
7. Extract it ```unzip marytts-installer-5.1.2.zip```

### Now you should have a folder called marytts that you can cd into.
4. Change folders with:  ```cd marytts-installer-5.1.2```
5. Then give it the intial test run with: ```./marytts```

### Now you should be able to test the system
Open a web browser and go to ```http://<ip_of_tts_server>:59125```

### Next install your language of choice
This [page](https://github.com/chrobione/Jasper2fork/wiki/Public-MaryTTS-Server) shows a list of all the languages and voices.

To install all of the voices type the following ```~/marytts-installer-5.1.2/marytts install``` 

Or to install a single voice  type the following ```~/marytts-installer-5.1.2/marytts install:cmu-slt```

Replacing the letters after ```:``` with your choice.  

**Hint: the bold words from [this wiki page](https://github.com/chrobione/Jasper2fork/wiki/Public-MaryTTS-Server) are the choices** 


### -well close to- Oneliner  to do a **Full LOAD LANGUAGE SUPPORT** 

Check with wiki and marytts for complete list of language support.

Make sure you are root with the # on the terminal. The script expects to drop sudo, to download and install the tts server.

Otherwise use ```sudo su``` 

Then this:

```add-apt-repository -y ppa:webupd8team/java && apt update && apt install -y oracle-java8-installer unzip build-essential git && exit ```

```wget http://mary.dfki.de/download/5.1.2/marytts-installer-5.1.2.zip && unzip marytts-installer-5.1.2.zip && cd marytts-installer-5.1.2 && ./marytts install ```


Now you need to update your ~/.jasper/profile.yml:
**Hint: the bold words from [this wiki page](https://github.com/chrobione/Jasper2fork/wiki/Public-MaryTTS-Server) are the voice selections**

```
# Text To Speech Config default is espeak-tts
# uncomment to use
tts_engine: mary-tts

mary-tts:
  server: 'yourserverip'
  port: '59125'
  language: 'en_US'
  voice: 'cmu-slt-hsmm'

```

**chrobi.me public server config:**

```
# Text To Speech Config default is espeak-tts
# uncomment to use
tts_engine: mary-tts

mary-tts:
  server: 'marytts.chrobi.me'
  port: '59125'
  language: 'en_US'
  voice: 'cmu-slt-hsmm'

```