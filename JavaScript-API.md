**All functions return a promise.**

### Starting the Player

``.start_player(opts)`` - starts Powder Player, also supports passing options

**Options**

``opts.protocol`` - optional, can be `http` or `https` (defaults to `http`)

``opts.host`` - optional, set host of web API server (defaults to `127.0.0.1`)

``opts.args`` - optional, set additional [command line arguments](https://github.com/jaruba/PowderPlayer/wiki/Command-Line-Args)

``opts.path`` - optional, set path for Powder Player executable, if not set the module will search for the player in the default locations


### Player Functions

``.state()`` - return an object in the form of `{ state: 'Playing' }`, the state can be: Opening, Buffering, Playing, Paused, Stopped, Ended, Error, to note: "Stopped" will also be received while the player is in the Main Menu screen


### Playback Functions

``.play()`` - start playing the current playlist item

``.pause()`` - pause player

``.toggle_pause()`` - toggles pause

``.time()`` - get current playback time, in milliseconds

``.set_time(i)`` - set current playback time, in milliseconds

``.jump_forward(i)`` - jump forward to that time, difference in milliseconds

``.jump_backward(i)`` - jump backward to that time, difference in milliseconds

``.progress()`` - get current playback progress (from `0.0` to `1.0`)

``.set_progress()`` - set to a Float (between `0.0` and `1.0`), it will seek to that position

``.duration()`` - get total length (in milliseconds) of the currently playing item, if this value is `-1`, then nothing is playing


### Playlist Functions

``.add_playlist(obj)`` - pass an object containing either `{ url: "..." }` (for magnet links and URLs) or `{ file: "..." }` with a video / audio file path to add it to the playlist

``.playlist()`` - get an array of metadata for all items in playlist

``.item_data()`` - get metadata for currently playing item

``.next()`` - start the next item in the playlist (if available)

``.prev()`` - start the previous item in the playlist (if available)


### Audio Functions

``.volume()`` - get current player volume (between `0` and `200`)

``.set_volume()`` - if set to an Integer (between `0` and `200`), it will set the volume to that value

``.muted()`` - get current player mute state (either `true` or `false`)

``.set_mute()`` - if set to a Boolean (either `true` or `false`), it will set the mute state to that value

``.toggle_mute()`` - toggles the player mute state


### Events

``.on("initialPlay",function)`` - triggers when the very first time the playback starts

``.on("Opening",function)`` - triggers when the player enters opening state

``.on("Buffering",function)`` - triggers when the player is in buffering state (returns an integer that represents the buffered percent)

``.on("Playing",function)`` - triggers when the player enters playing state

``.on("Paused",function)`` - triggers when the player enters paused state

``.on("Stopped",function)`` - triggers when the player enters stopped state, also triggers the very first time the Main Menu is opened

``.on("Ended",function)`` - triggers when the player finished playing all playlist items

``.on("Error",function)`` - triggers when the player has encountered an error and is unable to continue


### Other

``.close()`` - closes the player process