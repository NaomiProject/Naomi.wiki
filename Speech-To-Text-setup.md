# How To Configure the Speech To Text engine in the profile.yml file

#### WE DO NOT PROVIDE ANY GUARANTEE 

## Introduction

*What's a STT ?*

STT, for Speech To Text, is a computer program that can analyze voice recording and find out word and sentences said, it's somehow the ears of Naomi.

With **Naomi**, you have access to differents Speech To Text engines:

| Engine name          | Privacy Respect | Type | Self Hosting | Requests (free account) | Quality | Platform |
| --------------------- | -------| ------| -------|--------------| --------- | ---------- | 
| *[Wit.ai](#witai)* | 👎 | **On**line | NO | Unlimited | Really good | Any |
| *[Google Cloud STT](#google-cloud-stt)* | 👎 | **On**line | NO | **?** | Really good | Any |
| *[AT&T Speech API](#att-stt)* | 👎 | **On**line | NO | **?** | **?** | Any |
| *[IBM Watson](#ibm-watson)* | 👎 | **On**line | NO | **?** | **?** | Any |
| *[Pocketsphinx](#pocketsphinx)* | 👍 | **Off**line | **YES** | Unlimited | **?** | Linux 🐧 |
| *[Mozilla DeepSpeech](#mozilla-deepspeech)* | 👍 | **Off**line | **YES** | Unlimited | **?** | Linux 🐧 |
| *[Julius](#julius)* | 👍  | **Off**line | **YES** | Unlimited | **?** | Linux 🐧 |
| *[Kaldi](#kaldi-server)* | 👍  | **On**line | **YES** | Unlimited | **?** | Linux 🐧 |

#### **"?" Meaning never tested or unknown data**

Online solutions are generally easier to set up and more accurate, but may require paying a small monthly bill to the provider. If the provider changes their API, you will either need to fix the API yourself or wait until someone on the Naomi project has time to do it. Using an online solution necessarily requires you to share voice information with a third party, who may use that information for purposes you don't anticipate. For better privacy, we recommend using an offline solution. Even if you aren't concerned about privacy, we recommend using an offline solution for passive listening since most cloud STT providers charge for each audio recording processed.

To use Naomi without always-on internet access, you must use an offline solution.

## Setup STT in `~/.naomi/profile.yml`

if you have a `profile.yml` file, edit it with any text editor (Nano, Atom, VS code ...) copy the line of *the* speech To Text engine you want to use and add your token if needed

To edit it with nano (installed by default on Raspbian for Raspberry Pi), using SSH connection: 

`nano ~/.naomi/profile.yml`

**Need help ? Come talk on [our discord server](https://discord.gg/cVMrAbj)**

### Online solutions

#### Wit.ai

[https://wit.ai/](https://wit.ai/)

You'll need a token you can get for free by registering an account on the [Wit.ai website](https://wit.ai/) 

###### Setup `profile.yml`
```
active_stt:
  engine: witai-stt

witai-stt:
  access_token: <YOUR_WITAI_TOKEN_HERE>
``` 
#### Google Cloud STT 

[https://cloud.google.com/speech-to-text/](https://cloud.google.com/speech-to-text/)

You'll need a token you can get for free by registering an account on the [Google cloud website](https://cloud.google.com/speech-to-text/) 

❗️ **don't forget to enable billing, even if you use the free account, you have to enable it** ❗️

###### Setup `profile.yml`
```
active_stt: 
  engine: google-stt

google-stt:
  access_token: <your_google_speech_api_key_here>
``` 
#### AT&T STT

[https://developer.att.com/blog/at-amp-t-text-to-speech-and-speech-to-text-api-tutorial](https://developer.att.com/blog/at-amp-t-text-to-speech-and-speech-to-text-api-tutorial)

You'll need a token you can get for free by registering an account on the [AT&T developer program website](https://developer.att.com/blog/at-amp-t-text-to-speech-and-speech-to-text-api-tutorial) 

###### Setup `profile.yml`
```
active_stt: 
  engine: att-stt

att-stt:
  app_key: <your_app_key_here>
  app_secret: <your_app_secret_here>
``` 

#### IBM Watson

[https://www.ibm.com/watson/services/speech-to-text/](https://www.ibm.com/watson/services/speech-to-text/)

Speech-To-Text implementation which relies on the IBM Watson Speech To Text API.

This implementation requires an IBM Cloud Speech-To-Text API key to be present in profile.yml

To obtain an API key:
1. Sign up for a free IBM Cloud Account: https://console.bluemix.net/registration/
2. Create a Speech-To-Text Instance through the IBM Cloud console: https://console.bluemix.net/catalog/services/speech-to-text
3. Select your Speech-To-Text Instance and Click Service Credentials.
4. Click New Credential. Name Credential "OVIA Credential" or appropriate.
5. Add your credential username/password to your profile.yml.
6. Set the value of the 'stt_engine' key in your profile.yml to 'watson'

###### Setup `profile.yml`
```
        stt_engine: watson
        watson_stt:
            username: <YOUR_API_USERNAME>
            password: <YOUR_API_PASSWORD>
            model: en-US_BroadbandModel
```

### Offline solutions

#### Pocketsphinx

[https://github.com/cmusphinx/pocketsphinx](https://github.com/cmusphinx/pocketsphinx)

###### Install Pocketsphinx

[Here are the steps](https://github.com/NaomiProject/Naomi/wiki/Installing-Pocketsphinx-and-Phonetisaurus)

###### Setup `profile.yml`

```
active_stt: 
  engine: pocketsphinx-stt

#If none, it'll use the default directory instead
pocketsphinx:
  hmm_dir: <your_pocketsphinx_vocabulary_model_here>
  fst_model: <your_finite_state_transducer_model_here>
  phonetisaurus_executeable: <phonetisaurus_g2p -or- phonetisaurus_g2pfst>
``` 

#### Mozilla DeepSpeech

[https://github.com/mozilla/DeepSpeech](https://github.com/mozilla/DeepSpeech)

**Note that Mozilla DeepSpeech does not currently run well on the Raspberry Pi. We are working on getting a stripped down version running on the Raspberry Pi 3B/3B+.**

###### Install DeepSpeech

[Here are the steps](https://github.com/NaomiProject/Naomi/wiki/Installing-Mozilla-DeepSpeech)

###### Setup `profile.yml`
```
active_stt: deepspeech-stt
deepspeech:
  model: '<path to your output_graph.pb file>'
  alphabet: '<path to your alphabet.txt file>'
  language_model: '<path to your lm.binary file>'
  trie: '<path to your trie file>'
```

#### Julius

[http://julius.osdn.jp/en_index.php](http://julius.osdn.jp/en_index.php)

**Note that you will need to train your own acoustic model, which is a very complex task that we do not provide support for.**

###### Install Julius

[http://julius.osdn.jp/en_index.php](http://julius.osdn.jp/en_index.php)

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

[http://kaldi-asr.org/](http://kaldi-asr.org/)

###### Learn how to setup a kaldi server [here](http://kaldi-asr.org/doc/)

###### Setup `profile.yml`

```
active_stt: 
   engine: kaldigstserver-stt

kaldigstserver-stt:
    url: <your_kaldi_server_url_here>

```