# Prerequisites
## Create a Discord Application
- go to the [Discord Developer portal](https://discord.com/developers/applications)
- create a new application + bot
- create a bot invitelink using it's client id [here](https://discordapi.com/permissions.html)
- save the bot token for later
## get a Spotify Client ID + Secret
- login [here](https://developer.spotify.com/dashboard/) and create an application
## Install nodejs + npm
`sudo snap install node --classic --channel=14`

# Actual Installation

## Configuration
- run `git clone https://github.com/SudhanPlayz/Discord-MusicBot.git`
- go into the folder with `cd Discord-MusicBot`
- edit the botconfig.js with the tokens from earlier

### lavalink
use
```
host: "lava.link",
port: 80,
pass: "youshallnotpass"
```
or [host your own](https://github.com/freyacodes/Lavalink)

## Starting
- run `npm install`
- start the bot with `node index.js`

## [missing] Setting up the Dashboard
