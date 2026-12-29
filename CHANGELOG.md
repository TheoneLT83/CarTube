# Changelog

## 1.1.1 (app)

- **Settings**: a new page in the look of the other apps. Settings are in four groups (Video, While driving, Skip parts of
  videos, Lists and battery), and the choices of the one in hand show beside it. SponsorBlock's six rows have a group of
  their own.
- The account page (Settings) in the same look.
- Settings and the account page use less CPU: drawn again when something moves or is pressed, else once a second.

## 1.1.0 (app) and 1.3.0 (service)

RideTube's app 0.7.2 to 0.7.5 and service 0.5.13 to 0.5.16 (JustAnotherPU):

- **Subtitles**: a button in the player (page and full screen) and a setting, off by default. They come in the car's
  language, translated into it when the video has none in it. Needs the service 1.3.0: with an older one the button is
  not shown.
- The picture waits when the car holds the sound (a call, a navigation prompt) and goes on with it; it no longer runs ahead
  and freezes.
- When YouTube refuses the connection as a bot, nothing is looked up ahead for 10 minutes and downloads wait instead of
  failing. When the car changes to another connection (Wi-Fi, another phone), YouTube is asked again within seconds, and a
  video refused in the last 2 minutes and still on the screen plays again by itself, once.
- A decoder that fails to restart on a video it already showed is started again; the car no longer stays on H.264 for good.
- A live video says at once that it can't be played.

## 1.0.11 (app)

- **iDrive 8**: CarTube opens again. Its page said "did not load ... the kit was loaded without the app's entry module":
  the head unit can run the app's start-up file apart from the rest of its code, and the two now find each other.

## 1.2.2 (service)

RideTube's service 0.5.11 and 0.5.12 (JustAnotherPU):

- When the car refuses CarTube's sound ("audio connect: E_NOT_POSSIBLE", the car still busy with the previous
  sound), the service asks again after 1, 2, 3 and 4 seconds (10 seconds in all) before it shows the error. Other
  audio errors still get one retry.
- A phone call or a navigation prompt holding the sound at the moment a video's full audio finishes downloading no
  longer makes the sound come back further on: it comes back where it stopped.

## 1.0.10 (app) and 1.2.1 (service)

RideTube's service 0.5.9 (JustAnotherPU), and two of pinguinooo's RideTube Plus settings:

- **Sound after a pause**: when the car kept CarTube's sound on a connection of its own, the service makes a new one
  (before, nothing played until play was pressed again).
- Resuming paused far into a video no longer replays its first part past its end.
- The health check names the yt-dlp the fetches use ("(updated)" or "(bundled)").
- **Typing while driving** (a setting, off by default): the keyboard in any gear, at your own risk.
- **No internet**: a page that could not load says to connect the phone hotspot, and loads again once online.
- A new look, as in every app: tabs and buttons in normal case ("Pause", "Full screen"), the chosen tab lit from below
  with a glowing line, buttons with smaller corners and thin edges, Play/Pause lit in the theme's colour.
- A pressed button lights up with a ring spreading from it; the Now playing mark on a video's picture in normal case.

## 1.0.9 (app)

- **Video while driving** takes effect the moment you switch it on, parked or moving - no stop needed, even mid-drive.
  Off, the picture stops while driving and the sound plays on. (For a car coded for video in motion, at your own risk.)

## 1.0.8 (app)

- **Video while driving** no longer needs a stop at the start of every drive: once the setting is on (set earlier
  while parked), the picture stays while moving from the moment CarTube opens. Switching the setting on *while
  moving* still waits for a stop, so the picture cannot be brought up mid-drive; switching it off still drops it at
  once. (For a car coded for video in motion, as before.)

## 1.0.7 (app) and 1.2.0 (service)

RideTube's service 0.5.7 and 0.5.8 (JustAnotherPU), with CarTube's parts kept:

- **Repeat**: in the player (left of the full-screen controls, and beside Fill on the page player) and in Settings. With
  it on, a video plays again from 0:00 at its end: no new lookup, only the video's first minutes fetched again (a
  downloaded one, nothing).
- **Lighter playback**: after a minute of pause the decoder closes its session (it kept a core busy about 4 %).
- **Sound refused at the start** ("ITEM_UNPLAYABLE" before any of it played): the service waits 2 s and gives the
  player the file once more.
- A stop while a resumed video was restarting no longer makes the next video skip its resume point.
- The log names the audio stream the car got and each file given to the player.
- The decoder and yt-dlp are RideTube 0.5.7's.

## 1.1.0 (service)

The service brought up to RideTube's service 0.5.4 (JustAnotherPU), with CarTube's own parts kept (iDrive 8's interface
folders and audio route, the bot check's other players, plain error words):

- **Streams the part you watch**: only the video around where you are, up to 2 minutes ahead, in a RAM folder
  (`/run/cartube-media`); a far seek starts from there. Far fewer writes to the head unit's storage.
- **VP9** where YouTube has it at the chosen quality, H.264 otherwise; a head unit that can't decode VP9 falls back to
  H.264 and stays there. The decoder and yt-dlp are RideTube 0.5.4's.
- **The MGU Store's proxy**: set in the Store, used for the fetches and the name lookups.
- **Resumes at the later point**: where you left it in the car, or where YouTube has you from another device.
- **A voice assistant's pause** while it listens (root-only signals).
- **Audio on more head units**: the player's interface descriptions from MainApp, else the unit's catalog, else
  built in.
- **Sends nothing to a log server**: RideTube's log reports have no server in CarTube.

The service also answers downloads, a library and a phone remote, which the app does not show yet.

## 1.0.6 (app) and 1.0.3 (service)

- **The progress bar follows a finger**: in the player, full screen and the podcast view while driving, a finger
  dragged along the bar moves the scrubber with a bubble showing the time (and chapter) it goes to; the video goes
  there when it lets go. A tap on the bar jumps there. The controller on the bar still plays or pauses, and turning it
  still seeks 10 s a detent.
- **The steering wheel's next / previous**: a short press plays the next or previous video of the list it came from
  (previous: back to the start when more than 3 s in); held, it seeks, 10 s a step, faster after 3 s, one seek when
  let go. Only while CarTube plays or its page shows: with the radio on, the buttons stay the radio's.
- **Title, channel and picture on the car's media screens and the cluster**: the service writes them into the audio
  file the car's player plays (it takes nothing but the file), with the video's thumbnail as the cover.
- **Back to the start works**: the car's player ignored a seek to 0 ms; it now goes to 1 ms.
- **Letters the font lacks** (Romanian ș ț Ș Ț, Vietnamese and other accented letters) are drawn as the closest letter
  the font has instead of being left out of titles.
- (Ideas from JustAnotherPU's RideTube, GPL-3.0; written for CarTube.)

## 1.0.5 (app)

- **Two quick taps on the player's left or right third** skip 10 s back or on; each more tap soon after, 10 s more.
- **Smooth scrolling**: a page flicked up or down runs on after the finger lets go; a shelf follows the finger
  sideways, runs on and settles on a tile; the shelf's arrows glide it four tiles instead of jumping. A drag keeps the
  way it began (sideways or up and down). (Ideas from JustAnotherPU's RideTube, GPL-3.0.)

## 1.0.4 (app) and 1.0.2 (service)

- **Plays on through the whole list**: a video picked from a grid (Watch later, search results) is followed by the
  rest of the grid, not only the rest of its row of four.
- **Live videos say so at once**: a live (or upcoming, or just ended) video fails straight away with "Live videos
  can't be played yet", with no retries. YouTube offers those only as HLS, which needs ffmpeg, not on the head unit.
  (Both from JustAnotherPU's RideTube, GPL-3.0.)

## 1.0.3 (app) and 1.0.1 (service)

- **YouTube's "Sign in to confirm you're not a bot"**: asked of a connection YouTube distrusts. The service then tries
  YouTube's TV, Safari and mobile web players before it gives up; if none plays, the player says so in plain words
  (try another network: phone hotspot or Wi-Fi, or later). Age-restricted, members-only, private and blocked-country
  videos are said plainly too.
- **An error shows whole**: on the page in up to three lines, in Full screen in two.

## 1.0.2 (app)

- **BMW's status icons and clock show** at the top right of every page; only a video in Full screen covers them.

## 1.0.1 (app)

- **The picture shows**: the app reads the frames where the released decoder writes them (`/dev/shm/mgu-video-ridetube`); only the sound played.
- **Settings tab on iDrive 7 too**: the account and the settings (video while driving, quality, SponsorBlock...).

## 1.0.0 (app and service)

CarTube: RideTube (JustAnotherPU) and its iDrive 8 port (waliworld) as one app for iDrive 7 and iDrive 8, in the
idrive7-apps look, for TheoneLT83's MGU Store. Their history: `docs/history/`.

- **The pages are the tabs in BMW's title strip** (Home, Subscriptions, Search, Watch later, Now playing while
  something plays; Settings), as every idrive7-apps app; BMW's status icons and clock stay in view. No icon rail.
- **The player on the page**: the video on the left, on the right the title, the bar, the chapter and big -10 s,
  Play / Pause, +10 s, then the quality, **Full screen** and Fill / Fit. Full screen puts the video over the whole
  screen with RideTube's overlay; Back there returns to the page. While driving, the page player with the sound only.
  A failed play: Try again.
- **The internet from the MGU Store**: the state of its uplink (`/run/mgu-uplink/status.json`) at the top right of the
  page: Online · Wi-Fi / phone / USB, Connecting, Offline, or No MGU Store internet. The service requires `mgu-uplink`.
- **The idrive7-apps theme**: its background, text and accent red instead of RideTube's navy and pink.
- **Its own names**: `cartube` / `cartube8`, `cartube-d`, `cartube-node22`, `/run/cartube-d`, `/var/opt/cartube-d`,
  logging ids OAC1 / CTB8: it can sit beside RideTube.
- **The release**: one catalog for iDrive 7 and iDrive 8, published to this repository's `catalog` release on every
  change to `main`.
