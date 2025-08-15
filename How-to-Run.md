# How to run Detector

If you use our hosted bot, you can add it to your server via this [link](https://discord.com/oauth2/authorize?client_id=1270960638382051368). However, if you wish to self-host, follow these instructions, and you will likely want to use ActivitySQL and dashboard :

To clone and run this discord bot, you'll need [Git](https://git-scm.com), [Python](https://www.python.org/downloads/) and [Pip](https://nodejs.org/en/download/) installed on your computer. If you intend to use the dashboard, you will need [Node](https://nodejs.org/en/download). From your command line:

```bash
# Clone this repository
$ git clone https://github.com/badpinghere/dernal

# Go into the repository
$ cd dernal

# Install dependencies
$ pip install -r requirements.txt

# Rename env file and add your bot token and other configs
$ mv .env.example .env
$ nano .env

# Run the discord bot
$ python3 dernal.py
```

#### Webhook Script

To clone and run this webhook script, you'll need [Git](https://git-scm.com), [Python](https://www.python.org/downloads/) and [Pip](https://nodejs.org/en/download/) installed on your computer. From your command line:

```bash
# Clone this repository
$ git clone https://github.com/badpinghere/dernal

# Go into the repository
$ cd dernal/legacy

# Install dependencies
$ pip install -r requirements_legacy.txt

# Rename and edit config_template.ini
$ mv config_template.ini config.ini
$ nano config.ini

# Run the legacy app
$ python dernal_legacy.py
```

# How to use generateActivitySQL
```bash
# Run the activity script
$ python3 lib/generateActivitySQL.py
```
# How to use generateActiveGuilds
```bash
# Run the activeGuilds script
$ python3 lib/generateActiveGuilds.py
```