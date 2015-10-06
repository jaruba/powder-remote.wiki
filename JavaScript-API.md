

### Player Functions

``.startPlayer(args,cb)`` - "args" is an optional array of [command line arguments](https://github.com/jaruba/PowderPlayer/wiki/Command-Line-Args), the callback function is also optional, but recommended, as it is triggered when the player has finished loading

``.state()`` - get state in human readable format (can be "idle", "opening", "buffering", "playing", "paused", "stopping", "ended" or "error")

``.stateInt()`` - get state in int format - *Idle = 0, Opening = 1, Buffering = 2, Playing = 3, Paused = 4, Stopping = 5, Ended = 6, Error = 7*

### Playback Functions

``.play()`` - start playing the current playlist item

``.pause()`` - pause player

``.togglePause()`` - toggles pause

``.stop()`` - stops the player

``.playing()`` - returns true if the player is playing or false otherwise

``.position(float)`` - get/set playback time in milliseconds

``.time(i)`` - get/set normalized position in multimedia stream item given as a float value between [0.0 - 1.0]

``.rate(i)`` - get/set input speed given as float (1.0 for normal speed, 0.5 for half speed, 2.0 for twice as fast, etc.)

### Video Functions

``.width()`` - get video's original width

``.height()`` - get video's original height

``.length()`` - get video's total length in milliseconds

``.aspectRatio(string)`` - string, get/set aspect ratio (common values are "Default", "1:1", "4:3", "16:9", "16:10", "2.21:1", "2.35:1", "2.39:1", "5:4")

``.crop(string)`` - string, get/set crop (common values are "Default", "16:10", "16:9", "1.85:1", "2.21:1", "2.35:1", "2.39:1", "5:3", "4:3", "5:4", "1:1")

``.zoom(i)`` - int/float, get/set zoom, can be any positive number or float including 0 (zero hides the video feed completely)

``.fps()`` - get video's frames per second returned as a float (typically 60.0, 50.0, 23.976, etc.)

### Playlist Functions

``.addPlaylist(playlist)`` - Adds videos to the playlist (accepts strings, arrays and objects, see [supported parameters](https://github.com/jaruba/powder-remote/wiki/addPlaylist-Parameters)

``.next()`` - iterate to the next playlist item

``.prev()`` - iterate to the previous playlist item

``.itemCount()`` - returns the number of playlist items

``.itemDesc(i,cb)`` - returns the [media object](https://github.com/RSATom/WebChimera.js/wiki/JavaScript-API#vlcmedia) *(this method requires a callback function)*

``.currentItem(i)`` - get/set the current playlist item

``.playItem(i)`` - set the current playing playlist item

``.removeItem(i)`` - removes a playlist item

``.clearPlaylist()`` - clears the current playlist and stops the player

``.advanceItem(i, count)`` - change item position within playlist

### Audio Functions

``.volume(i)`` - get/set volume (can be an integer between 0 and 200, if no value set it will return the current volume)

``.toggleMute()`` - toggle mute

``.mute(bool)`` - get/set mute (boolean, if no value set it will return the current mute state)

``.audioCount()`` - returns the number of audio tracks available

``.audioTrack(i)`` - gets/sets currently playing audio track by index number, a value of 0 means the audio is/will be disabled

``.audioDesc(i,cb)`` - returns the i-th audio track name. 0 corresponds to disable and 1 to the first audio track. *(this method requires a callback function)*

``.audioDelay(i)`` - change audio track delay (in milliseconds, can be positive or negative number)

``.audioChan(string)`` - string, get/set audio channel (can be "error", "stereo", "reverseStereo", "left", "right" or "dolby")

``.audioChanInt(i)`` - int, get/set audio channel in int format - *Error = -1, Stereo = 1, Reverse Stereo = 2, Left = 3, Right = 4, Dolby = 5*

### Subtitle Functions
External subtitles are set in [.addPlaylist()](https://github.com/jaruba/powder-remote/wiki/addPlaylist-Parameters)

``.subTrack(i)`` - get/set the currently playing subtitle (internal video subtitles and external subtitles)

``.subDesc(i,cb)`` - returns an object with information about the subtitle track (includes: language, type, url, ext) *(this method requires a callback function)*

``.subDelay(i)`` - change subtitle track delay (in milliseconds, can be positive or negative number)

``.subCount()`` - returns the total number of subtitles (interval video subtitles and external subtitles)

### UI Functions

``.toggleFullscreen()`` - toggles fullscreen mode

``.fullscreen(bool)`` - boolean, true - maximize, false - minimize, if no value set, it will return the screen state

``.notify(string)`` - string, echoes a message to the video surface. (the text slowly fades out after 1 second)

``.close()`` - exit Powder Player

### Torrent

``.torrentPause()`` - pauses download for all the files of the current torrent

``.torrentPlay()`` - starts downloading all the files of the current torrent

``.mediaFiles()`` - returns the array of media files from the torrent and relevant data for each of them, if this list is not yet available, the method will return `false`

### Events

``.on("MediaChanged",function)`` - triggers when the playlist item has changed

``.on("Opening",function)`` - triggers when the player enters opening state

``.on("Buffering",function)`` - triggers when the player is in buffering state (returns an integer that represents the buffered percent)

``.on("Playing",function)`` - triggers when the player enters playing state

``.on("Paused",function)`` - triggers when the player enters paused state

``.on("Stopped",function)`` - triggers when the player enters stopped state

``.on("Ended",function)`` - triggers when the player finished playing all playlist items

``.on("Error",function)`` - triggers when the player has encountered an error and is unable to continue

``.on("State",function)`` - triggers when the event has changed (returns a string, can be "idle", "opening", "buffering", "playing", "paused", "stopping", "ended" or "error")

``.on("StateInt",function)`` - triggers when the event has changed (returns a int, values can be 0 - 7)

``.on("Time",function)`` - triggers when the player's time changed (returns a int, the current playback position in milliseconds)

``.on("Position",function)`` - triggers when the player's position changed (returns a float, the current playback position from 0.0 to 1.0)

``.on("TorrentProgress",function)`` - triggers when the download progress of the torrent has changed (returns a int, values can be 0 - 100)