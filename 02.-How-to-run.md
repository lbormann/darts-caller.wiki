# RUN IT

You can run by source or run an os-specific executable (recommended).


## Run by executable

### Example: Windows 

Create a shortcut of the executable; right click on the shortcut -> select properties -> add [Arguments](#Arguments) in the target input at the end of the text field.

Example: C:\Downloads\darts-caller.exe -U "your-autodarts-email" -P "your-autodarts-password" -B "your-autodarts-board-id" -M "absolute-path-to-your-media-files"

Save changes.
Click on the shortcut to start the application.


## Run by source

### Example: Linux

Copy the default script:

    cp start.sh start-custom.sh

Edit and fill out [Arguments](#Arguments):

    nano start-custom.sh

Make it executable:

    chmod +x start-custom.sh

Start the script:

    ./start-custom.sh



## Arguments


### *`-U / --autodarts_email`*

**REQUIRED:** Your autodarts.io registered email-address.

### *`-P / --autodarts_password`*

**REQUIRED:** Your autodarts.io registered password. Make sure you disable 2FA (Two-Factor-Auth).

### *`-B / --autodarts_board_id`*

**REQUIRED:** Your autodarts.io registered board-id. You can find your Board-ID in Board-Manager.

### *`-M / --media_path`*

**REQUIRED:** Setup an absolute-path where voice-packs should be located.

Make sure the given path doesn't reside inside main-directory (darts-caller).

Examples: 
- (Windows): C:\Users\Luca\Desktop\Programme\autodarts\darts-caller-speaker
- (Linux): /home/luca/autodarts/darts-caller-speaker

Side note: this folder will be targeted for voice-pack-downloads/installs (-DL).


### *`-MS / --media_path_shared`*

If you do not want to configure same sounds again for every individual voice-pack, you can specify an absolute path to a shared directory. Every voice-pack will use the sounds of that directory. Have a look at [supported SOUND-FILE-KEYS](#SOUND-FILE-KEYS). Moreover make sure the given path neither resides inside main-directory (darts-caller) nor inside media-path (-M).

Side note: sounds located in that directory will override sounds located in voice-pack(s).

### *`-V / --caller_volume`*

You can lower the local playback volume in relation to current system volume. 
'1.0' is max volume. '0.5' is "half" volume.

Default: '1.0'

Side note: The web-caller has its own volume control.

### *`-C / --caller`*

Sets a specific voice-pack as caller. On start the application displays a list of installed voice-packs; copy the name of chosen one and paste it here.

Side note: You can change the caller/voice-pack anytime in the web-caller.

### *`-R / --random_caller`*

The application will randomly choose a voice-pack. If you use this functionality, the application only considers most recent version of a voice-pack by finding its highest version number by name. Example: 'en-US-Joey-Male-v3'. Because there is no voice-pack with name 'en-US-Joey-Male-v4', version is 'v3' (en-US-Joey-Male-v3).

- '0' = random caller deactivated (instead use -C to set your favorite caller)
- '1' = random caller for every match-start
- '2' = random caller for every leg

Default: '1'

### *`-RL / --random_caller_language`*

Filters randomly chosen voice-pack by its language.

- '0' = every language
- '1' = english
- '2' = french
- '3' = russian
- '4' = german
- '5' = spanish
- '6' = dutch

Default: '1'

Side note: You can change that option anytime in the web-caller.

### *`-RG / --random_caller_gender`*

Filters randomly chosen voice-pack by its gender.

- '0' = every gender
- '1' = female
- '2' = male

Default: '0'

Side note: You can change that option anytime in the web-caller.

### *`-CCP / --call_current_player`*

The application will call playernames for certain events like "you require", "leg/set start", "leg/set end".

- '0' = call current playername deactivated
- '1' = call current playername activated
- '2' = call current playername activated also on every playerchange

Default: '1'

Side note: You can change that option anytime in the web-caller.

### *`-CBA / --call_bot_actions`*

The application will call bot actions.

- '0' = call bot actions deactivated
- '1' = call bot actions activated

Default: '1'

Side note: You can change that option anytime in the web-caller.

### *`-E / --call_every_dart`*

The application will call every thrown dart.

- '0' = call every dart deactivated
- '1' = SINGLE-DART-SCORE: call every dart by multiplicated score of field-number and field-multiplier (for example: you hit a triple 20, resulting in calling sound-file-key '60') 
- '2' = SINGLE-DART-NAME: call every dart by field-name (for example: you hit a triple 20, resulting in calling sound-file-key 't20' if available, else falls back to sound-file-key 'triple' and sound-file-key '20') 
- '3' = SINGLE-DART-EFFECT: call every dart by using sound-effects (for example: you hit a triple 20, resulting in calling sound-file-key 'effect_t20' if available, else falls back to 'effect_triple')

Default: '0'

Side note: You can change that option anytime in the web-caller.

### *`-ETS / --call_every_dart_total_score`*

The application will call total score if call-every-dart is active ('1', '2', '3').

- '0' = call total score deactivated
- '1' = call total score activated

Default: '1'

### *`-PCC / --possible_checkout_call`*

The application will call and repeat 'x' times a particular checkout until configured value 'x' is reached. 
If configured value 'x' is reached it will playback sound-file-key 'ambient_checkout_call_limit' instead. 
If possible-checkout`s remaining value changes it will call and repeat 'x' times a particular checkout until configured value 'x' is reached.

For playback the application uses two SOUND-FILE-KEYS: 'you_require' and 'c_2-c_170' (fallback to '2-170'). If 'you_require' is not available it will fallback to single sound-file-key: 'yr_2 to yr_170'.

Default: '1' (x = 1 => call a particular possible checkout one time)

Side note: You can change that option anytime in the web-caller.

### *`-PCCYO / --possible_checkout_call_yourself_only`*

If you set this to '1' the application will only call if there is a checkout possibility and the current player is you (associated to your board-id). 
This functionality won't work if your board is offline.

- '0' = call possible checkout for every player
- '1' = call possible checkout only for yourself

Default: '0'

Side note: You can change that option anytime in the web-caller.

### *`-A / --ambient_sounds`*

If you set this to value between '0.1' and '1.0' the application will playback SOUND-FILE-KEYS ambient_*. 
The configured value will be multiplied by caller-volume (-V). As an example: caller-volume = '0.8' and ambient-sounds = '1.0' resultung in '0.8' relative to your system-volume.

Default: '0.0'

### *`-AAC / --ambient_sounds_after_calls`*

If you set this to '1', SOUND-FILE-KEYS ambient_* will wait until main-calls are finished.

Default: '0'

### *`-DL / --downloads`*

The application will download 'x' available voice-packs that are not already installed. Installation path is the value of -M. 

Default: '3'

### *`-DLLA / --downloads_language`*

If you want to filter downloads for a specific language.

- '0' = every language
- '1' = english
- '2' = french
- '3' = russian
- '4' = german
- '5' = spanish
- '6' = dutch

Default: '1'

### *`-DLN / --downloads_name`*

If you want to filter downloads to a specific voice-pack. For example you could set a value 'en-US-Joey-Male'.

### *`-ROVP / --remove_old_voice_packs`*

The application will remove old voice-packs folders from your disk.

Default: '0'

### *`-BAV / --background_audio_volume`*

You can not hear any calls as your music is way too loud? Try to set this to '0.03'.

Default: '0.0' (no background-audio-muting)

Side Note: only availble for windows-os and local playback (LPB = 1).

### *`-LPB / --local_playback`*

The application will playback audio by using your local speakers.

Default: '1'

### *`-WEBDH / --web_caller_disable_https`*

If you set this to '1' the application will run all connection services with insecure http/ws protocol. It's NOT recommended! 
Also you won't be able to use video-/voice-calls on web-caller.

Default: '0'

### *`-HP / --host_port`*

The application provides a websocket-service. Other extensions like darts-extern or darts-wled can connect to this service (wss://ip:port).
For a list of json-examples look at 'broadcast-examples.dat' - who knows maybe you build your own extension upon this?!

Default: '8079'

### *`-DEB / --debug`*

The application outputs extended event-information.

Default: '0'

