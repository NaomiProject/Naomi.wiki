# How To Change Jasper2fork Default Language manually: 

On jasper, default language is English en-US

1. First install the software that allow us to compile .po files (that contain translations)

- `sudo apt-get install gettext`

2. Then go into the jasper folder 

- `cd ~/Jasper2fork` 

3. Launch the following command, that compile every .po files 

- `./compile_translations.py`

4. Modify the profile.yml to change your language

- `cd ~/.jasper`

5. Make sure that you create the profile.yml via the populate.py in `/home/pi/Jasper2fork/jasper`  

- `ls -a`

6. There should be a file named `profile.yml` if yes, then you can edit it

- `sudo nano profile.yml`

7. and add a line with :

- `language: your-language` (with 1 space) 

8. available language: deutch 'de-DE', french 'fr-FR'

#### Example: 

- `language: de-DE`

to skip the "nano" editor, use the Ctrl + X, and then type enter