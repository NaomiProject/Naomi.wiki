# How to configure Snowboy hotword detection engine in profile.yml 

## Why do we use it ? 

Snowboy is an offline hotword detection engine that allow us to call Jasper without using always-on online services that could spy us directly in our home.

You're **not obligated** to use Snowboy, but its **really** recommended

## Use Snowboy

#### Use our model and help us to train it: By helping us reaching 2000 training, our model will become an universal model it mean there will be no need to train it again and it will work for everyone.

- [English model](https://snowboy.kitt.ai/hotword/408) 
- [French model](https://snowboy.kitt.ai/hotword/21237) 




#### Create your own model: To create your own model, go on the [snowboy website](https://snowboy.kitt.ai/), open a free account and start record your model ("Create Hotword" button) 3 times, 



Once it's done, check if your model work and download the generated `.pmdl` file

### Use this model 

rename your .pmdl file into `Jasper.pmdl` and place it into the folder `~/j2f/`

### Set it up in `profile.yml` 

To edit this file:

`sudo nano ~/.jasper/profile.yml`

and then copy/paste the following lines:

```
passive_stt:
  engine: snowboy-stt

snowboy:
model: 'Jasper.pmdl'

```