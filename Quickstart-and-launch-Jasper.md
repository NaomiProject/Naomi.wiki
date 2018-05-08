# To launch Jasper normally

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

**Need help ? Come talk on [our Discord server](https://discord.gg/kSnVC9C)**

## How to launch Jasper from CLI 

Basically if you want to launch Jasper, open terminal on Linux or your Raspberry Pi device using SSH connexion and type the following commands: 

``cd ~/j2f/``

and then type: 

``python Jasper.py`` 

### Advanced stuff for Developers/Makers

You can launch Jasper with differents arguments using the command line:

here's the syntax:

 `python Jasper.py <arguments>`

|      **Arguments**     |     **Description**     |
|------------------------|-------------------------|
|  `--debug`             | Show debug messages        |
|  `--list-plugins`      | List plugins and exit      |
|  `--list-audio-devices`| List audio devices and exit|
|  `--local`             | Use text input instead of a real microphone                     |
|  `--batch`             | Batch mode using a text file with text commands audio filenames at each line |