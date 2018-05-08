# Create your own modules

## Work in progress, planning to change the whole tutorial in the comming days.

## 1. Requirement

First, create a folder in `/plugins/speechhandler` with the name of your module

`~/j2f/plugins/speechhandler/your_plugin_name`

Basicaly, you have to create 3 files: 

* `your_module.py` which contain the main code
* `_init_.py` for _initialize_ the module, 
* `plugin.info` that _contain informations about the module_

and a folder named `locale` that contain all _**the translations files (.po)**_

the three should look like this: 

![](https://image.ibb.co/ggdkAv/module_architecture.png)


## 2. First steps

### A- Components of your_module.py, based on the life plugins
```
# -*- coding: utf-8 -*-
import random
from jasper import plugin " ==> you have to import these library to use Jasper"


class "NAMEOFYOURPLUGIN"(plugin.SpeechHandlerPlugin):
    def get_phrases(self):
        return [self.gettext("WORD1"), 
                self.gettext("WORD2"), 
                self.gettext("WORD..."), 
                ... ]                    "==> words used to call your module"                    

    def handle(self, text, mic):
        
        """ main part of the module """ 
        
        """
        Responds to user-input, typically speech text, by relaying the
        meaning of life.
        Arguments:
        text -- user-input, typically transcribed speech
        mic -- used to interact with the user (for both input and output)
        """
        messages = [
            self.gettext("It's 42, you idiot."),
            self.gettext("It's 42. How many times do I have to tell you?")
        ]

        message = random.choice(messages)

        mic.say(message)

    def is_valid(self, text):
        """
        Returns True if the input is related to the meaning of life. .  ==> This return a boolean value if 
                                                                            one of the word in the sentence is a word      in get_phrases method
        Arguments:
        text -- user-input, typically transcribed speech
        """
        return any(p.lower() in text.lower() for p in self.get_phrases())

```
Explanation:

`self.gettext` method is to internationalize (to translate the project) and is connected to the .po files in the `locale` subfolder.


### B- _ main _.py

```
from your_module.py import "NAMEOFYOURPLUGIN"
```
"NAMEOFYOURPLUGIN" is the class from your_module.py

### C- plugin.info template

```
[Plugin]
Name = Your plugin name
Version = Version of your plugin
License = License of your plugin
URL = website of your plugin, or github page
Description = description of your plugin

[Author]
Name = name or nickname of the author
URL = link of the autor website, or github page
```

### D- translation file (.po) in the locale folder, template based on the life plugin translation file

```

# Jasper Meaning of Life Plugin 
# Copyright (C) 2015 Shubhro Saha, Charlie Marsh & Jan Holthuis
# This file is distributed under the same license as the Jasper package.
#
#, fuzzy
msgid ""
msgstr ""
"Project-Id-Version: Jasper 2.0\n"
"Report-Msgid-Bugs-To: https://github.com/jasperproject/jasper-client/issues\n"
"POT-Creation-Date: 2015-10-30 19:00+0100\n"
"PO-Revision-Date: 2015-10-30 19:00+0100\n"
"Last-Translator: Jan Holthuis <jan.holthuis@ruhr-uni-bochum.de>\n"
"Language: en_US\n"
"MIME-Version: 1.0\n"
"Content-Type: text/plain; charset=UTF-8\n"
"Content-Transfer-Encoding: 8bit\n"

#: life/life.py:8
msgid "MEANING OF LIFE"
msgstr ""

#: life/life.py:20
msgid "It's 42, you idiot."
msgstr ""

#: life/life.py:21
msgid "It's 42. How many times do I have to tell you?"
msgstr ""

```
if you want to use an other language, i'll have to translate between the quotations marks  ```msgstr ""```  and create a new file, every module translation file have to be based on an English translation file
like fr_FR.po, don't forget to change the language line, every revisions and creations (POT-Creation-Date ...) dates and add your name/nickname. 

an exeample with the french file (fr_FR.po) on the same plugin:

```

# Jasper Meaning of Life Plugin 
# Copyright (C) 2015 Shubhro Saha, Charlie Marsh & Jan Holthuis
# This file is distributed under the same license as the Jasper package.
#
#, fuzzy
msgid ""
msgstr ""
"Project-Id-Version: Jasper 2.0\n"
"Report-Msgid-Bugs-To: https://github.com/jasperproject/jasper-client/issues\n"
"POT-Creation-Date: 2015-10-30 19:00+0100\n"
"PO-Revision-Date: 2016-06-18 00:28+0100\n"
"Last-Translator: translator name <e-mail>\n"
"Language: fr_FR\n"
"MIME-Version: 1.0\n"
"Content-Type: text/plain; charset=UTF-8\n"
"Content-Transfer-Encoding: 8bit\n"

#: life/life.py:8
msgid "MEANING OF LIFE"
msgstr "Sens de la vie"

#: life/life.py:20
msgid "It's 42, you idiot."
msgstr "C'est 42, idiot"

#: life/life.py:21
msgid "It's 42. How many times do I have to tell you?"
msgstr "C'est 42. combien de fois dois-je te le dire?"

```