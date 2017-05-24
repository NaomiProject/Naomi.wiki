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
6. ```sudo pip install -r python_requirements.txt ```
7. ```./compile_translations.sh```
8. ```cd jasper```
9. ```python populate.py``` 

Then you can refers to the [profile.yml explanation](https://github.com/jasper2fork/j2f/wiki/Example-profile.yml-Explained) to customize Jasper
***

***
  