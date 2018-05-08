### This is work in progress

Here is the from scratch instructions using the 2016-05-27-raspbian-jessie-lite.img.

**Assumptions:**

1. Your able to connect via ssh
2. You have ran through ```sudo raspi-config```
3. You have internet for the pi

### Instructions

1. ```sudo apt update``` 
2. ```sudo apt upgrade```
3. ```sudo apt install git nano python-pip python-pyaudio python3-pyaudio```
4. ```git clone https://github.com/jasper2fork/j2f.git```
5. ```cd j2f```

## Start with Jasper

Once you've downloaded/installed Jasper and its dependencies, you'll soon able to use it, but first, add your crendencial by
launching this command:

`python ~/j2f/jasper/populate.py `

This program will guide you by creating a profile to use Jasper.

then setup manually this file, adding others really importants things like:

* [Personnal informations](https://github.com/jasper2fork/j2f/wiki/Personal-profile-setup)
* [Speech To Text](https://github.com/jasper2fork/j2f/wiki/Speech-To-Text-setup) 
* [Text To Speech](https://github.com/jasper2fork/j2f/wiki/Text-To-Speech-setup) 
* [Audio engine](https://github.com/jasper2fork/j2f/wiki/Audio-setup)
...
6. ```sudo pip install -r python_requirements.txt ```
7. ```./compile_translations.sh```
8. ```cd jasper```
9. ```python populate.py``` 

Then you can refers to the [profile.yml explanation](https://github.com/jasper2fork/j2f/wiki/Example-profile.yml-Explained) to customize Jasper.
  