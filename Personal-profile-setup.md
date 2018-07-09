# How to add personal information in profile.yml 

**We do no provide any guarantee, except the following one:**

**Personal informations will never be used for commercial/statistics purpose**, we just think that your assistant become more *personal* with them. 

## Introduction 

In Naomi you can use personal information (only if you want) like:
  - Your name (or nickname)
  - Your phone number
  - Your language
  - Your email adress (*deprecated*)
    - your email adress
    - your email account password

**Remember : Personal informations will never be used for commercial/statistics purpose**
  
**Need help ? come talk on our [discord server](https://discord.gg/cVMrAbj)**

## Setup in `profile.yml` 

* **On Rasbperry Pi**

To edit this file, type the following command 

`sudo nano ~/.jasper/profile.yml`

* **On Computer**

use your favourite editor (Atom, VS, notepad++ ...) and edit the file `~/.jasper/profile.yml`

### Name

the First name will be how Naomi will address you

``` 
# First name how Naomi will address you
first_name: Yourname
# Last or Surname
last_name: Yourlastname

```
### Phone number - *deprecated*

```
# Phone number you can receive text messages on.  
phone_number: 'xxxxxxxxxxx'
```

### Email Adress  - *strongly deprecated*

Use your email adress to send mail with Naomi

**:warning: TEXT STORED PASSWORD IS REALLY UNSECURE, You try at your own risk.**

```
# Warning GMAIL CONFIG IS UNSECURE PLAIN TEXT STORED PASSWORD
gmail_address: email@gmail.com
gmail_password: xxxxxxxx

# This sends alerts. false = text message. true = email message.
prefers_email: false

```
### Language

**You have to [compile language](https://github.com/NaomiProject/Naomi/wiki/Making-it-work-with-another-Language) before**

Available one are:
 - **English** (default)
 - **French/Français:** 'fr-FR'
 - **Deutch:** 'de-DE'

Want to help us to translate the project ? Join our [discord server](https://discord.gg/cVMrAbj) 😉 

#### Edit `profile.yml`

``` 
language: your_language
```


