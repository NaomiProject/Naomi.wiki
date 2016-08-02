If you want to change language (default is English en-US)

- sudo apt-get install gettext

- in Jasper2fork folder ('cd /home/pi/Jasper2fork') make './msgfmt.sh' to compile all the .po files in .mo files 

- modify the profile.yml (
    - in home/pi (type 'cd')
    - ls -a
    - cd .jasper
    -make sure that you create the profile.yml via the populate.py in /home/pi/Jasper2fork/jasper with ls -a
    -if you already create the profile, do 'nano profile.yml'
    -and add a line with :

language: your-language (with 1 space) 

available language: deutch 'de-DE', french 'fr-FR'