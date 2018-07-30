# To launch Naomi normally

**Need help ? Come talk on [our Discord server](https://discord.gg/knequ9t)**

Basically if you want to launch Jasper, open terminal on Linux or your Raspberry Pi device using SSH connexion and type the following commands: 

``cd ~/Naomi/``

and then type: 

``python Jasper.py`` 

### Advanced stuff for Developers/Makers

You can launch Naomi with differents arguments using the command line:

here's the syntax:

 `python Jasper.py <arguments>`

|      **Arguments**     |     **Description**     |
|------------------------|-------------------------|
|  `--debug`             | Show debug messages        |
|  `--list-plugins`      | List plugins and exit      |
|  `--list-audio-devices`| List audio devices and exit|
|  `--local`             | Use text input instead of a real microphone                     |
|  `--batch`             | Batch mode using a text file with text commands audio filenames at each line |