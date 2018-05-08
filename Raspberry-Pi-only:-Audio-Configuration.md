# How to setup sound on Raspberry Pi

**This is the hardest part to setup, but don't worry, if you follow theses steps, everything *should* be ok :wink:**

Let's start:

### Test audio input 

Open a terminal on your RaspberryPi and type the following command to record:

`rec test.wav`

then press ctrl-c shortcut to stop

and type this to hear your recording: 

`mplayer test.wav`

if you hear something like your voice, **everything is ok
and you can stop this tutorial now** 👍🎉

but if not ...

### Setup audio 

#### Audio output

Type `aplay -l` to display every audio output devices (aka speakers)

the command output should be something like that: 

``` 
card 0: ALSA [bcm2835 ALSA], device 0: bcm2835 ALSA [bcm2835 ALSA]
  Subdevices: 7/8
  Subdevice #0: subdevice #0
  Subdevice #1: subdevice #1
  Subdevice #2: subdevice #2
  Subdevice #3: subdevice #3
  Subdevice #4: subdevice #4
  Subdevice #5: subdevice #5
  Subdevice #6: subdevice #6
  Subdevice #7: subdevice #7
card 0: ALSA [bcm2835 ALSA], device 1: bcm2835 ALSA [bcm2835 IEC958/HDMI]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
card 1: Headset [Logitech USB Headset], device 0: USB Audio [USB Audio]
  Subdevices: 0/1
  Subdevice #0: subdevice #0
```
Here you can see we have:

- An analog audio output is on the card 0 and subdevice 0 (card0,  device0)
- An USB audio output is on the card 1 and subdevice 0 


#### Audio input

Type `arecord -l` to list every audio input devices (aka microphones)

the command output should be something like that: 

``` 
List of CAPTURE Hardware Devices 
card 1: Headset [Logitech USB Headset], device 0: USB Audio [USB Audio]
  Subdevices: 0/1
  Subdevice #0: subdevice #0
```
Here we can see an USB microphone input on card 1 and subdevice 0

#### Create the appropriate .asoundrc file 

We're going to manage to:
- Use the analog output as our audio output (speakers on the jack port)
- Use the USB input as our audio input (microphone on the USB)

Type the following commands: 

`sudo nano /home/pi/.asoundrc`

and type, following your parameters:

```
pcm.!default {
   type asym
   playback.pcm {
     type plug
     slave.pcm "hw:1,0"
   }
   capture.pcm {
     type plug
     slave.pcm "hw:1,0"
   }
}
```
Close this file and then restart alsa (linux audio manager) using this command:

`sudo /etc/init.d/alsa-utils restart`

and try again to record, if you can hear your voice, everything is ok 👍🎉 and you can go to the next step ...
