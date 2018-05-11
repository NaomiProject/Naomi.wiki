### This is work in progress

**Assumptions:**

1. Your able to connect via ssh
2. You have ran through ```sudo raspi-config```
3. You have internet for the pi

### Instructions

1. ```sudo apt update``` 
2. ```sudo apt upgrade```
3. ```sudo apt install git nano python-pip python-pyaudio python3-pyaudio```
4. ```git clone https://github.com/TheOVIAproject/OVIA.git```
5. ```cd OVIA```
6. ```sudo pip install -r python_requirements.txt ```
7. ```./compile_translations.sh```

**Need help ? come talk on [our Discord server](https://discord.gg/cVMrAbj)**

## Start with Jasper

Once you've downloaded/installed OVIA and its dependencies, you'll soon able to use it, but first, add your crendencial by
launching theses commands:

`cd jasper`

then:

`python populate.py`

This program will guide you by creating a profile to use OVIA.

then setup manually this file, adding others really importants things like:

* [Personnal informations](https://github.com/TheOVIAproject/OVIA/wiki/Personal-profile-setup)
* [Speech To Text](https://github.com/TheOVIAproject/OVIA/wiki/Speech-To-Text-setup) 
* [Text To Speech](https://github.com/TheOVIAproject/OVIA/wiki/Text-To-Speech-setup) 
* [Audio engine](https://github.com/TheOVIAproject/OVIA/wiki/Audio-setup)

Then you can refers to the [profile.yml explanation](https://github.com/TheOVIAproject/OVIA/wiki/Example-profile.yml-Explained) to customize OVIA.
  