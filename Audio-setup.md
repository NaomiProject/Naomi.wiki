# Jasper audio setup in `profile.yml`

Help needed for this wiki, incomplete at this moment because of missing informations.

**Need help ? come talk on [our Discord server](https://discord.gg/xvsSzT6)**

You have to choose one of the 2 audio engines availlable on Jasper:

* PyAudio
* Alsa

### Setup

To edit it, use any editor on your computer (Atom, notepad++, VS community, nano)

By default on Raspberry pi, there's nano preinstalled 

**to edit the `profile.yml` file, type the following command:**

`sudo nano ~/.jasper/profile.yml`

Then copy/paste the profile for engine you want to use and fill it with your configuration

to close nano, use ctrl + x

#### Setup PyAudio 

```
#Audio configuration

audio_engine: pyaudio

audio:
  # Microphone setup
  input_device: default
  
  input_samplerate: 16000
  # Speakers setup
  output_device: default
```

#### Setup Alsa

```
audio_engine: alsaaudio

audio:
  # Microphone setup
  input_device: default
  
  input_samplerate: 16000
  # Speakers setup
  output_device: default
``` 