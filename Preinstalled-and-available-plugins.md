## Jasper come with preinstalled plugins:

* Birthday (using Facebook API)
* Clock
* Gmail (using Gmail API)
* Hackernews
* Life (H2G2 Joke)
* Mdpcontrol (Music Player daemon)
* News
* Notification
* Unclear
* Weather (Yahoo Weather API) - *Deprecated*, alternative in progress


## Birthay

The Birthday make you remember your friends and familly birthdays, using the Facebook API services

### Use it:

**triggers word are:** *Birthday*

**Example:** "Jasper, what are the birthday of today ?"

### setup Facebook in `profile.yml`:

```
keys:
  FB_TOKEN:
```

## Clock

Clock plugin give you the time.

### Use it:

**triggers word are:** *Time*

**Example:** "Jasper, what time is it ?"

## Gmail 

Fetches a list of unread email objects from a user's Gmail inbox.

### Use it:

**triggers word are:** *Email*, *Inbox*

**Example:** "Jasper, what are the inbox emails ?"

### setup Gmail in `profile.yml`:

```
gmail_address: email@gmail.com
gmail_password: xxxxxxxx
```

## Life (H2G2 nerd Joke)

Responds to user-input, typically speech text, by relaying the true meaning of life (42).

### Use it:

**triggers word are:** *MEANING OF LIFE*

**Example:** "Jasper, what's the meaning of life ?"