## Naomi come with preinstalled plugins:

* Birthday (using Facebook API)
  * **Try it:** "Naomi, do i have Facebook notifications?"

* Clock
  * **Try it:** "Naomi, What’s the time?

* Gmail (using Gmail API)
  * **Try it:** "Naomi, Do I have any email?"

* Life (H2G2 Joke)
  * **Try it:** "Naomi, What is the meaning of life?"

* Mdpcontrol (Music Player daemon) with Spotify
  * **Try it:** "Naomi, Play bohemian Rhapsody" 

* News
  * **Try it:** "Naomi, What’s in the news?"
  
* Notification
  * **Try it:** "Naomi, any Facebook notifications?
  
* Unclear
  
* Weather (Yahoo Weather API) - *Deprecated*, alternative in progress
  * **Try it:** "Naomi, How’s the weather?… What’s the weather like tomorrow?"
  

**Need help ? come talk on [our Discord server](https://discord.gg/cVMrAbj)**

## Birthay

The Birthday make you remember your friends and familly birthdays, using the Facebook API services

**triggers word are:** *Birthday*

**Example:** "Naomi, Who has a birthday today?"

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

**Example:** "Naomi, what time is it ?"

**Available languages:**
* English
* French
* Deutch 

## Gmail 

Fetches a list of unread email objects from a user's Gmail inbox.

**triggers word are:** *Email*, *Inbox*

**Example:** "Naomi, what are the inbox emails ?"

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

**Example:** "Naomi, what's the meaning of life ?"

**Available languages:**
* English
* French
* Deutch 

## MdpControl (Music Player daemon)

Control your MPD server and listen to music using Spotify

**triggers word are:** *MUSIC*, *SPOTIFY*

**Example:** "Naomi, play Bohemian Rhapsody by Queen"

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

**Example:** "Naomi, what are the news ?"

**Available languages:**
* English
* French
* Deutch 

## Notifications

Get notifications from Facebook, Naomi tell you when you have a notification, no triggers needed.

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

## OpenWeather

Get weather forecasts from OpenWeatherMap

To get your API key, you have to create a free account on the [OpenWeatherMap](https://openweathermap.org/) website

**Triggers word are:** *Weather*, *Today*, *Tomorrow*, *Temperature*, *Forecast*

**Example:** "Naomi, what's the weather today ?"

**Available languages:**
* English
* French

#### setup Weather in `profile.yml`:

``` 
weather:
  city_name: 'YOUR_CITY_NAME'
  country: 'FR' ' #example
  unit: celsius *OR* farenheit  
  api_key: 'YOUR_OpenWeatherMap_KEY_HERE'
```
