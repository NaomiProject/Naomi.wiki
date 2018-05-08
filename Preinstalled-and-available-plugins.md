## Jasper come with preinstalled plugins:

* Birthday (using Facebook API)
* Clock
* Gmail (using Gmail API)
* Life (H2G2 Joke)
* Mdpcontrol (Music Player daemon)
* News
* Notification
* Unclear
* Weather (Yahoo Weather API) - *Deprecated*, alternative in progress

**Need help ? come talk on [our Discord server](https://discord.gg/kSnVC9C)**

## Birthay

The Birthday make you remember your friends and familly birthdays, using the Facebook API services

**triggers word are:** *Birthday*

**Example:** "Jasper, what are today's birthay ?"

**Available languages:**
* English
* French
* Deutch 

#### setup Facebook in `profile.yml`:

```
keys:
  FB_TOKEN:
```

## Clock

Clock plugin give you the time.

### Use it:

**triggers word are:** *Time*

**Example:** "Jasper, what time is it ?"

**Available languages:**
* English
* French
* Deutch 

## Gmail 

Fetches a list of unread email objects from a user's Gmail inbox.

**triggers word are:** *Email*, *Inbox*

**Example:** "Jasper, what are the inbox emails ?"

**Available languages:**
* English
* French
* Deutch 

#### setup Gmail in `profile.yml`:

```
gmail_address: email@gmail.com
gmail_password: xxxxxxxx
```

## Life (H2G2 nerd Joke)

Responds to user-input, typically speech text, by relaying the true meaning of life (42).

**triggers word are:** *MEANING OF LIFE*

**Example:** "Jasper, what's the meaning of life ?"

**Available languages:**
* English
* French
* Deutch 

## MdpControl (Music Player daemon)

Control your MPD server and listen to music

**triggers word are:** *MUSIC*, *SPOTIFY*

**Example:** "Jasper, play Bohemian Rhapsody by Queen"

**Available languages:**
* English
* French
* Deutch 

#### setup MdpControl in `profile.yml`:

```
mpdclient:
  server: <server_adress>
  port: <server_port>
  password: <server_password>

```

## News

Stay informed what's going on

**Triggers word are:** *NEW*, *HEADLINE*

**Example:** "Jasper, what are the news ?"

**Available languages:**
* English
* French
* Deutch 

## Notifications

Get notifications from Facebook, Jasper tell you when you have a notification, no triggers needed.

**Available languages:**
* English
* French
* Deutch 

#### setup Facebook in `profile.yml`:

```
keys:
  FB_TOKEN:
```
## Unclear

Dummy module to handle unknown speech, no triggers.

**Available languages:**
* English
* French
* Deutch 

## Weather - *Deprecated* 

Get weather forecasts from wunderground.cèom

**Triggers word are:** *Weather*, *Today*, *Tomorrow*, *Temperature*, *Forecast*

**Example:** "Jasper, what's the weather today ?"

**Available languages:**
* English
* French
* Deutch 

#### setup Weather in `profile.yml`:

``` 
weather:
  location: <place_you_live>
  unit: celsius/fahrenheit
```
