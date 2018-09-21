# How To Configure the Text To Speech engine in the profile.yml file manually

### We do not provide any guarantee

## Introduction

*What's a TTS ?*

TTS, stand for Text To Speech, is a software that transform text into speeches, it's the Naomi voice somehow

Naomi provide support for numerous engines: 

| Engine name          | Privacy Respect | Type | Self Hosting | Requests (free account) | Quality | Platform |
| --------------------- | -------| ------| -------|--------------| --------- | ---------- | 
| [*Google TTS*](#google-tts)  | :-1: | **On**line  |     NO   |   50/day     |    Perfect | Any|
| [*Microsoft TTS*](#microsoft-tts) | :-1: | **On**line  |    NO    |   5000/month |    Perfect  | Any |
| [*Festival*](#festival)          | :+1: | **Off**line | **Yes**  | Unlimited | Good  | Linux :penguin: |
| [*Espeak*](#espeak)    | :+1: | **Off**line | **Yes** | Unlimited | Bad | Linux  :penguin: |
| [*SvoxPico*](#svoxpico)   | :+1: | **Off**line | **Yes** | Unlimited | Really good | Linux  :penguin: |
| [*Flite*](#flite)    | :+1:  | **Off**line | **Yes** | Unlimited | ? | Linux  :penguin: |
| [*mary TTS*](#mary-tts)  |:+1: | **On**line| **Yes** | Unlimited |Really good | Linux  :penguin: |
| [*SayOSX*](#sayosx)   | :+1: | **Off**line | **Yes** | Unlimited |Perfect |Mac OSX only |
| [*Cereproc*](#cereproc)  | :+1: | **On**line | **Yes** |Unlimited | Really good| Any | 

## Setup TTS  in `~/.jasper/profile.yml`

if you have a profile.yml file, edit it with any text editor (Nano, Atom, VS code ...) copy the line of *the* Speech To Text engine you want to use and add your token if needed.

To edit it with nano (installed by default on Raspbian for Raspberry Pi), using SSH connection:

`sudo nano ~/.jasper/profile.yml`

**Need help ? Come talk on [our discord server](https://discord.gg/cVMrAbj)**

#### Google TTS

###### Set it up in `profile.yml`
```
tts_engine: google-tts
```

#### Microsoft TTS

###### Set it up in `profile.yml`
```
tts_engine: mstranslator-tts
```

#### Festival

**Only English is available at this moment**

###### Install Festival

`sudo apt-get install festival festvox-kallpc16k`

###### Set it up in `profile.yml`


```
tts_engine: festival-tts

festival-tts:
  voice: 'Voice_you_want_to_use_for_festival'

```

#### Espeak

###### Install Espeak

`sudo apt-get install espeak`

###### Set it up in `profile.yml`

```
tts_engine: espeak-tts

#Optional parameters
espeak-tts:
  voice: 'default+m3'   #Optional
  pitch_adjustment: 40  #Optional
  words_per_minute: 160 #Optional

```
#### SvoxPico

###### Install SvoxPico

`sudo apt-get install libttspico-utils`

###### Set it up in `profile.yml`

```
tts_engine: pico-tts
```

#### Flite

###### Install Flite

`sudo apt install flite`

[Here are the steps for installing from source and/or installing additional voices](http://www.festvox.org/flite/)

###### Set it up in `profile.yml`

```
tts_engine: flite-tts

flite-tts: 
  voice: 'voice_you_want_to_use'

```

#### Mary TTS

###### Install your MaryTTS server

MaryTTS is too heavy and memory-hungry to be installed on a Raspberry Pi, to use it you'll have to setup a server
[here are the steps](https://github.com/NaomiProject/Naomi/wiki/Making-your-own-marytts-server) or use a server provided by the community.

###### Set it up in `profile.yml`


```
tts_engine: mary-tts

mary-tts:
  server: 'your_mary_server_link'  
  port: 'your_mary_server_port'
  language: 'your_language' # en_US by default 
  voice: 'voice_you_want_to_use'

```

#### Say OSX

Only available on Mac OSX platform

```
tts_engine: osx-tts
```

#### Cereproc

###### Install your Cereproc server

[Follow steps here](https://www.cereproc.com/fr/products/server)

###### Set it up in `profile.yml`

```
tts_engine: cereproc-tts

cereproc-tts:
  account_id: 'your_account_id'
  password:  'cereproc_server_password'
  voice: 'voice_you_want_to_use'

```
