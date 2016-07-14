# Setting Up

To get set up, you need your Amazon account to be added to our list of QA accounts. @jasonw is handling the process for doing that, so message him on Slack to get set up.

Once you are added, you will have the "Plex for Alexa" skill active in your Alexa profile. You can use it from any Alexa-enabled device, such as an Amazon Echo, Amazon Fire TV, Lexi on iOS, or even EchoSim, an online Echo simulator: https://echosim.io/

# Known Issues

* Right now there is no specific error handling for any errors from the Plex API. We need to identify what errors can happen from the API and what responses/behavior is more appropriate than the generic "something went wrong, the error has been logged" message we use currently.
* If the chosen server or client go offline or change configuration (IP, etc), the skill will be unable to reach them, and error handling is not in place to try to fix it. Using the "change primary server" and "change primary player" intents is necessary for making sure they are set correctly.

# Usage

All commands must invoke the skill's name, which is currently **My Plex**. You can invoke it by saying:
> * Alexa, launch My Plex and [_intent_]
> * Alexa, ask My Plex to [_intent_]
> * Alexa, tell My Plex to [_intent_]

## Intents
Here are the currently-implemented commands ("Intents" in Alexa parlance):

### "Link my Plex account"
This will kick off the oAuth card to your Alexa app (https://alexa.amazon.com) so that you can link Alexa to your Plex account. This should happen automatically if you try any other command before you have oAuthed, so this actual Intent shouldn't be needed very often in practice, but it's handy for testing.

### "Change my primary server"
Presents a list of online and owned servers so that you can set which one Alexa will be talking to. If you only have one valid choice, it will simply be chosen automatically.

### "Change my primary player"
Presents a list of online players currently connected to your primary server so that you can choose which one will be used for playback commands

### "Reset my preferences"
This is a quick way to reset your server and player. The skill will pick the first server in your account and the first player attached to that server. This is implemented more for debugging purposes than anything else.

### "What's on Deck?"
Lists the media that is on deck

### "Play", "Pause", "Stop", "Jump Back"
Sends the respective command to your primary player.

### "Put on Game of Thrones"
This is the big one. It will start playback of the media you requested. This currently supports:
* TV Show Names (plays the next On Deck episode, otherwise episode 1)
* Episode Names (plays the episode)
* Movie Titles (plays the movie)
* Music Artists (shuffles music by the artist)
* Music Albums (plays the album, non-shuffle)
* Music Tracks (plays the track)

Behind the scenes, this simply does a PMS-side search for the spoken media (using the new Hubs Search API) and then handles it based on the media type above. Each one of those works a bit differently in the code so each needs some good testing.

In addition, there are separate sub-Intents that will restrict which media types will be valid search results. Examples of all of them are:
* TV Show: "start the tv show Game of Thrones"
* Movie: "put on the movie Nightcrawler"
* Music Artist: "shuffle music by Beyonce"
* Music Album: "play the album 21"
* Music Track: "play the song who let the dogs out"

### "Put on a high rated episode of It's Always Sunny"
Puts on a random episode of the specified TV show, chosen from the top 20% rated options

### "Play season 2 episode 10 of The Simpsons"
Puts on the specified TV show. This has some logic to allow a couple different extra formats:
* "Play episode 203" will play season 2, episode 3
* "Play episode 5" will play season 1, episode 5

### "Suggest something to watch"
This will use the hubs API to pick a random suggestion of a movie or TV show to watch. Several hubs are supported, and they are simply chosen at random currently. It will ask you if you want to watch what she suggested, to which you can reply yes or no. Yes will start playback.