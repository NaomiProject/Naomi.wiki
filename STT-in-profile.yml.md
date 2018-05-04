# How To Configure the Speech To Text engine in the profile.yml file

#### WORK IN PROGRESS

#### WE DO NOT PROVIDE ANY GUARANTEE 

## Introduction

*What's a STT ?*



With **Jasper**, you have access to differents Speech To Text engines:

- **Online solutions**: 
  - [Wit.ai](https://wit.ai/)
  - [Google Cloud STT](https://cloud.google.com/speech-to-text/)
  - [AT&T Speech API](https://developer.att.com/blog/at-amp-t-text-to-speech-and-speech-to-text-api-tutorial)

- **Offline solutions**:
  - [Pocketsphinx](https://github.com/cmusphinx/pocketsphinx)
  - [Julius](http://julius.osdn.jp/en_index.php)
  - [Kaldi](http://kaldi-asr.org/) 

For accuary and really good undestanding, online solutions are better

For privacy reasons and use Jasper without internet access, we recommend to use offline solutions

## Setup TTS in ~/.jasper/profile.yml

if you have a profile.yml file, edit it with any text editor (Nano, Atom, VS code ...) copy the line of *the* Text To speech system you want to use and add your token if needed

### Online solutions

#### Wit.ai

You'll need a token you can get for free by registering an account on the [Wit.ai website](https://wit.ai/) 

```# Speech To Text engine with witai-stt example
active_stt:
  engine: witai-stt

witai-stt:
  access_token: <YOUR_WITAI_TOKEN_HERE>
``` 
#### Google Cloud STT 

You'll need a token you can get for free by registering an account on the [Google cloud website](https://cloud.google.com/speech-to-text/) 

❗️ **don't forget to enable billing, even if you use the free account, you have to enable it** ❗️

```
active_stt: 
   engine: google-stt

google-stt:
    access_token: <your_google_speech_api_key_here>
``` 
#### AT&T STT

You'll need a token you can get for free by registering an account on the [AT&T developer program website](https://developer.att.com/blog/at-amp-t-text-to-speech-and-speech-to-text-api-tutorial) 

```
active_stt: 
   engine: att-stt

att-stt:
    app_key: <your_app_key_here>
    app_secret: <your_app_secret_here>
``` 
### Offline solutions

#### Pocketsphinx

###### Install Pocketsphinx

###### Setup profile.yml

```
active_stt: 
   engine: pocketsphinx-stt

#If none, it'll use the default directory instead
pocketsphinx:
    hmm_dir: <your_pocketsphinx_vocabulary_model_here>
``` 

#### Julius

###### Install Julius


###### Setup profile.yml
```
active_stt: 
   engine: julius-stt

#If none, it'll use the default directory instead 
julius:
    hmmdefs: <your_julius_vocabulary_model_here>

``` 

#### Kaldi server

###### Learn how to setup a kaldi server [here](http://kaldi-asr.org/doc/ )

###### Setup profile.yml

```
active_stt: 
   engine: kaldigstserver-stt

kaldigstserver-stt:
    url: <your_kaldi_server_url_here>

```