# Create your own modules

## Work in progress, planning to change the whole tutorial in the comming days.

## Requirements

First, create a folder in `/plugins/speechhandler` with the name of your module

`~/Naomi/plugins/speechhandler/your_plugin_name`

Basicaly, you have to create 3 files: 

* `your_module.py` which contain the main code
* `_init_.py` for _initialize_ the module, 
* `plugin.info` that _contain informations about the module_

and a folder named `locale` that contain all _**the translations files (.po)**_

the tree should look like this: 

![](https://image.ibb.co/ggdkAv/module_architecture.png)

We will explain why we need them later.

**Need help ? Come talk with us on [our Discord server](https://discord.gg/cVMrAbj)**

## Developer API 

### Standard module 

*Active* interaction with Naomi, trigger Naomi with hotword and ask it to execute a module.

#### Getting started 

We will use the life plugin as our example.

The basic functionality: *You ask Naomi about the meaning of life, and he responds with some variation on “It’s 42.”*

We will answer to theses questions:

* What keywords do we need to recognize in the user’s speech?
* What does valid input to this module look like?
* What do we do with valid input?

but first to use the Naomi API, import the following library in your python program:

```python
from jasper import plugin
```
and define the main class:

```python
class <Plugin_name>(plugin.SpeechHandlerPlugin):
```

#### What keywords do we need to recognize in the user’s speech?

We're thiking about words Naomi need to detect in the user's speech, what words does the speech-to-text system need to be able to identify when the user speaks into the microphone

As previously mentioned, we keep the speech-to-text dictionary small to improve accuracy, so **we ask that every module makes public the exact words it will need to detect from speech input.**

In code, we will need a method in your class named `get_phrases` that return a list of keyword with the `self.gettext` function that allow us to translate our modules.
Here's an example:

```python
def get_phrases(self):
    return [self.gettext("MEANING OF LIFE"), self.gettext("WHAT IS LIFE")]

```
If your module doesnt require any, don't use this function.

#### What does valid input look like ?

we’re thinking about the translated text that the module will interpret: that is, once the speech-to-text system has done its work, what valid text inputs will this module accept?

In terms of code, the interface requests a method, in your class, named `isValid(input)` that returns True if the input is valid for this module, and False otherwise.

For Life.py, we just want the user input to contain some variation of “meaning of life”, such as “What’s the meaning of life?” or “Tell me the meaning of life”, which we accomplish as follows:

```python
   def is_valid(self, text):
        """
        Returns True if the input is related to the meaning of life.
        Arguments:
        text -- user-input, typically transcribed speech
        """
return any(p.lower() in text.lower() for p in self.get_phrases())
```
Any word used in the `isValid` method should be included in return of the `get_phrases` function. How can you detect a word if the speech-to-text system never identifies it?

#### What do we do with valid input?

This is the heart of the module: you know you’ve been passed valid input, so what do you do next? The interface requires a method `handle(input, mic, profile)`, where input is the parsed speech, mic is the mic object (used for speaking and taking in additional user input), and profile is the user profile.

In Life module, we simply spout out a response:

```python
def handle(text, mic, profile):
    messages = ["It's 42, you idiot.",
                "It's 42. How many times do I have to tell you?"]

    message = random.choice(messages)

    mic.say(message)
```

#### What if user input is accepted by multiple modules?

The `handle` method will typically make active use of the user input (i.e., `text`), as in the following example.

This is a valid concern. Say you have both the ‘News’ and ‘Hacker News’ modules installed on your Naomi device, and the user input is “What’s on Hacker News?”. The ‘News’ module accepts any input with the (case-insensitive) string “news” in it; the ‘Hacker News’ module accepts any input with the (case-insensitive) string “hacker news” in it. So both would accept this input; but running more than one module is somewhat nonsensical. Which gets priority?

The more reasonable choice would be to pass it to the ‘Hacker News’ module. Why? It has more specific requirements on accepting user input and will trigger fewer false positives. The key idea, then, is to give a higher ‘priority’ to modules that accept more specific user input.

Modules can thus define an optional method `get_priority(self)``. Priorities work like CSS z-indices: their absolute value is meaningless, as modules are merely sorted by their priorities.

```python
def get_priority(self):
    return 4
```

In the above example, the ‘Hacker News’ module defines PRIORITY = 4, while the ‘News’ module defines PRIORITY = 3. So if we’re passed in “What’s on Hacker News?”, the ‘Hacker News’ module will be checked first and will subsequently be passed in the input.

If a module does not define a PRIORITY, it will be defaulted to 0. Note that the ‘Unclear’ module has PRIORITY equal to Python’s smallest possible integer.

#### User interaction

Some modules require user interaction. For example, in the News module (News.py), we ask the user if they want to be emailed links to the top headlines.

In such cases, these methods will come in handy:

1. `mic.say(message)`: reads out the `message` string to the user.
2. `mic.activeListen()`: beeps (to alert the user that input is required) and listens until the user has finished speaking, returning the parsed speech.

`mic.activeListen()` has a few optional arguments, but the default settings are sufficient for most use-cases.

#### Profile

All modules have complete access to `profile.yml` file located in `~/.jasper/, the user’s profile. This allows you to send texts or emails, read out timezone-sensitive dates, etc. The profile is simply a dictionary (see the Profile Guide for more).

A good example of using the user profile can be found in the clock module, where we take note of the user’s timezone when reading off the time:

```python
def handle(self, text, mic):
    tz = app_utils.get_timezone(self.profile)
    now = datetime.datetime.now(tz=tz)
    if now.minute == 0:
       fmt = "It is {t:%l} {t:%p} right now."
    else:
       fmt = "It is {t:%l}:{t:%M} {t:%p} right now."
    mic.say(self.gettext(fmt).format(t=now))
```

The profile is also useful for accessing permissions tokens, passwords, and more. In Birthday.py, we grab the user’s Facebook permissions token from the profile in order to find out their friends’ birthdays:

```python
def handle(text, mic, profile):
    oauth_access_token = profile['keys']["FB_TOKEN"]
    ...
```
Of course, as the profile is just a dictionary, it can be extended in whatever way you’d like.

#### Finishing Steps

Naomi will automatically detect your module on restart and begin to respond to the user inputs you defined as valid in isValid(text). 

**See an example [Here](https://github.com/NaomiProject/Naomi/blob/master/plugins/speechhandler/life/life.py)**

### Notification module (*maybe deprecated*)

The interaction here is *passive*: Naomi will do some silent monitoring of some information stream (e.g., checking Twitter or email) and speak when there is something important to report.

#### The Basic Architecture

As Notification modules run in the background, they require their own threads. The main idea is that these Notifier’s have some operation in which they scrape or check for notifications, which are then stored in a thread-safe Queue and, soonafter, reported by Jasper.

All the code for notifications can be found in Notifications module


### `_main_.py` file 

`_main_.py` is the initialization file, follow this syntax:

```python
from your_module.py import <Plugin_name>
```
<Plugin_name> is the class from `<your_module_name>.py` file:

```python
class <Plugin_name>(plugin.SpeechHandlerPlugin):
```

### plugin.info file

Plugin.info are every informations about the plugins like the author, the version ...

For every loaded plugins, plugins.info are displayed in CLI when you launch Naomi with the `--list-plugins`` argument.

Here's the template:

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

### translation files (.po) 

The program must be in English first and then translate it using theses files (to avoid by example that someone hear French sentences while he's Deutch).

Every translation files (.po) are in the locale folder,

when you use `self.gettext` method, the string that follow this method is linked to the translation file, you can then translate your program in an other language (make sure your your translations are in the same order of appearance as the python program)

template based on the life plugin translation file:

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
if you want to use an other language, you'll have to translate between the quotations marks  ```msgstr ""```  and create a new file, every module translation files have to be based on an English translation file
like `fr-FR.po`, don't forget to change the language line, every revisions and creations (POT-Creation-Date ...) dates and add your name/nickname. 

an example with the French translation file (fr-FR.po) on the same plugin:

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