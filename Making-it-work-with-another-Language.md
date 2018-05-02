# How To Change Jasper2fork Default Language: 

On jasper, default language is English en-US

First install the software that allow us to compile .po files (that contain translations)

- `sudo apt-get install gettext`

Then go into the jasper folder 

- `cd ~/Jasper2fork` 

Launch the following command, that compile every .po files 

- `./msgfmt.sh`

Modify the profile.yml to change your language

- `cd ~/.jasper`

Make sure that you create the profile.yml via the populate.py in `/home/pi/Jasper2fork/jasper`  

- `ls -a`

There should be a file named `profile.yml` if yes, then you can edit it

- `sudo nano profile.yml`

 and add a line with :

- `language: your-language` (with 1 space) 

available language: deutch 'de-DE', french 'fr-FR'

#### Example: 

- `language: de-DE`

to skip the "nano" editor, use the Ctrl + X, and then type enter