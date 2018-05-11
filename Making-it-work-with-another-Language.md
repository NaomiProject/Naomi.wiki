# How To Change OVIA Default Language manually: 

On OVIA, default language is English en-US

**1. First install the software that allow us to compile .po files (that contain translations):**

- `sudo apt-get install gettext`

**2. Then go into the jasper folder:**

- `cd ~/OVIA` 

**3. Launch the following command, that compile every .po files:**

- `./compile_translations.py`

**4. Modify the profile.yml to change your language:**

- `cd ~/.jasper`

**5. Make sure that you create the profile.yml via the populate.py program in `/home/pi/OVIA/jasper` by checking in the current folder:** 

- `ls -a`

**6. There should be a file named `profile.yml` if yes, then you can edit it:**

- `sudo nano profile.yml`

**7. and add a line with :**

- `language: your-language` (with 1 space) 

**8. available language:** 

- **Deutch**: 'de-DE'
- **French**: 'fr-FR'
- **English**: 'en-US' (default) 

**Need help ? Come talk [on our Discord server](https://discord.gg/cVMrAbj)

#### Example: 

- `language: de-DE`

to skip the "nano" editor, use the Ctrl + X, and then type enter