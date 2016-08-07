# Create your own modules

## 1. Requirement

First, create a folder in /plugins/speechhandler with the name of your module
Basicaly, you need to create 3 files: your_module.py which contain the main code, _**_main_.py**_ for _initialize_ the module, _plugin.info_** that _contain information about the module_
Don't forget to create a folder named 'locale' that contain all _**the translations files (.po)**_

## 2. First steps

### A- Components of your_module.py

### B- _ main _.py

### C- plugin.info

### D- translation files

```
# Jasper Clock Plugin 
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

#: clock.py:9 clock.py:35
msgid "TIME"
msgstr ""

#: clock.py:23
#, python-format
msgid "It is {t:%l} {t:%P} right now."
msgstr ""

#: clock.py:25
#, python-format
msgid "It is {t:%l}:{t.minute} {t:%P} right now."
msgstr ""

```