### This is work in progress

## Manual installation with sources

**Assumptions:**

1. You're able to connect via ssh
2. You have finished setting up your pi with ```sudo raspi-config```
3. You have internet for the pi

### Instructions

1. ```sudo apt update``` 
2. ```sudo apt upgrade```
3. ```sudo apt install git nano python-pip python-pyaudio python3-pyaudio gettext```
4. ```git clone -b naomi-dev https://github.com/NaomiProject/Naomi.git```
5. ```cd Naomi```
6. ```sudo pip install -r python_requirements.txt ```
7. ```./compile_translations.sh```

**Need help ? come talk on [our Discord server](https://discord.gg/cVMrAbj)**

## Image installation (coming soon 😉) 


## Running Naomi

You'll be able to use Naomi once you've downloaded/installed it and its dependencies, but first you must create a configuration file located at ~/.naomi/profile.py. You do this by running the Populate.py program.

`[~]$ cd Naomi`

then:

`[~/Naomi]$ ./Populate.py`

This program will help you through creating a profile (Populate will run automatically if you run Naomi without a profile file).

There may be additional options you have to set up manually, adding really important things like:

* [Personal informations](https://github.com/NaomiProject/Naomi/wiki/Personal-profile-setup)
* [Speech To Text](https://github.com/NaomiProject/Naomi/wiki/Speech-To-Text-setup) 
* [Text To Speech](https://github.com/NaomiProject/Naomi/wiki/Text-To-Speech-setup) 
* [Audio engine](https://github.com/NaomiProject/Naomi/wiki/Audio-setup)

Then you can refer to the [profile.yml explanation](https://github.com/NaomiProject/Naomi/wiki/Example-profile.yml-Explained) to customize Naomi.
