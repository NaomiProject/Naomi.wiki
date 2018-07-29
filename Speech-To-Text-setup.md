# How To Configure the Speech To Text engine in the profile.yml file

#### WE DO NOT PROVIDE ANY GUARANTEE 

## Introduction

*What's a STT ?*

STT, for Speech To Text, is a computer program that can analyze voice recording and find out word and sentences said, it's somehow the ears of Naomi.

With **Naomi**, you have access to differents Speech To Text engines:

| Engine name          | Privacy Respect | Type | Self Hosting | Requests (free account) | Quality | Platform |
| --------------------- | -------| ------| -------|--------------| --------- | ---------- | 
| *[Wit.ai](https://wit.ai/)* | 👎 | **On**line | NO | Unlimited | Really good | Any |
| *[Google Cloud STT](https://cloud.google.com/speech-to-text/)* | 👎 | **On**line | NO | **?** | Really good | Any |
| *[AT&T Speech API](https://developer.att.com/blog/at-amp-t-text-to-speech-and-speech-to-text-api-tutorial)* | 👎 | **On**line | NO | **?** | **?** | Any |
| *[Pocketsphinx](https://github.com/cmusphinx/pocketsphinx)* | 👍 | **Off**line | **YES** | Unlimited | **?** | Linux 🐧 |
| *[Julius](http://julius.osdn.jp/en_index.php)* | 👍  | **Off**line | **YES** | Unlimited | **?** | Linux 🐧 |
| *[Kaldi](http://kaldi-asr.org/)* | 👍  | **On**line | **YES** | Unlimited | **?** | Linux 🐧 |

#### **"?" Meaning never tested or unknown data**

For accuracy, really good undestanding and easy to use, online solutions are better

For privacy reasons and to use Naomi without internet access, we recommend to use offline solutions

## Setup TTS in `~/.jasper/profile.yml`

if you have a `profile.yml` file, edit it with any text editor (Nano, Atom, VS code ...) copy the line of *the* speech To Text engine you want to use and add your token if needed

To edit it with nano (installed by default on Raspbian for Raspberry Pi), using SSH connection: 

`sudo nano ~/.jasper/profile.yml`

**Need help ? Come talk on [our discord server](https://discord.gg/cVMrAbj)**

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

[Here are the steps](https://github.com/aaronchantrill/jasper-client/blob/master/PocketSphinx_setup.md)

###### Setup `profile.yml`

```
active_stt: 
  engine: pocketsphinx-stt

#If none, it'll use the default directory instead
pocketsphinx:
  hmm_dir: <your_pocketsphinx_vocabulary_model_here>
``` 

#### Julius

**Note that you will need to train your own acoustic model, which is a very complex task that we do not provide support for.**

###### Install Julius

[Here are the steps](https://julius.osdn.jp/juliusbook/en/desc_install.html)

###### Setup `profile.yml`
```
active_stt: 
  engine: julius-stt

#If none, it'll use the default directory instead 
julius:
    hmmdefs: <your_julius_vocabulary_model_here>

``` 

#### Kaldi server

###### Learn how to setup a kaldi server [here](http://kaldi-asr.org/doc/)

###### Setup `profile.yml`

```
active_stt: 
   engine: kaldigstserver-stt

kaldigstserver-stt:
    url: <your_kaldi_server_url_here>

```