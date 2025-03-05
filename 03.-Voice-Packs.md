# Voice Packs

## Downloads & Voice-packs

After launching the application, "voice-packs" are automatically downloaded. A voice-pack represents a specific speaker, comprised of a collection of audio files. These audio files can be accessed by the application to announce your scored points. The application features a wide variety of voice-packs, encompassing different languages and genders. 
Due to the potentially lengthy process of downloading and extracting all voice-packs, the number of downloads is initially limited to a small selection of English-speaking speakers. However, you can lift this restriction. During the download phase, there is no calling functionality. Returning to the definition of a "voice-pack": it contains all the audio files necessary to ensure a complete "calling experience." Each audio file within it is named according to a specific schema, enabling the application to recognize the content (or intended content) based on the file name. For instance, the file "gameon.mp3" contains an audio track where the speaker announces the start of the game. If, hypothetically, this file were renamed "game.mp3," the application would fail to interpret it since the content association would be lost. "gameon" serves as a valid "sound-file-key," whereas "game" does not. The application is equipped with an extensive repertoire of valid [SOUND-FILE-KEYS](#SOUND-FILE-KEYS). 
The available voice-packs for download are periodically expanded, such as with the addition of new audio files for player names (gathered separately through a process on autodarts.io). If you're interested in knowing how to ensure your player name is included in future voice-packs, please read the [rules](https://discord.com/channels/802528604067201055/1146376616264597647/1148254133963477044) on Discord and adjust your name accordingly.

## How can I add sounds to a voice-pack?

Every downloaded voice-pack contain all sound-files of category 'MAIN', 'LOBBY', 'SINGLE-DART-SCORE' and 'SINGLE-DART-NAME'. So you're good to go without the need to add extra sounds.
If you would like to extend a voice-pack, for example to add sound-files-keys of category 'AMBIENT' like "ambient_gameshot" or "ambient_playerchange", copy them into --media_path_shared (-MS) to make them usable for every voice-pack.
In addition you can place multiple sounds for a sound-file-key. Therefor you have to add a "+" to the filename. After the "+" you can add whatever text you prefer; as an example: let`s say we want multiple sounds for the 'ambient_gameshot' sound-file-key. Our default file is 'ambient_gameshot.mp3'. Now we add some more: 'ambient_gameshot+1.mp3', 'ambient_gameshot+2.mp3', 'ambient_gameshot+BEST.mp3'. This logic is not limited to the "ambient_gameshot" sound-file-key - this logic applies to every sound-file-key.


## How can I add my own voice-pack?

Create or copy a folder in the path you defined for -M (--media_path) containing every sound-file-key you wish to be included. Make sure you follow the [rules of valid SOUND-FILE-KEYS](#SOUND-FILE-KEYS).
It is advantageous for the folder to adhere to the naming convention. For example: "en-gb-russ-bray-male" (country-region-name-gender).

## SOUND-FILE-KEYS

***EVERY SOUND-FILE NEEDS TO BE .mp3 or .wav***


### LOBBY

- {playername}
- average
- 0-180
- left

### MAIN:

- hi
- {playername} (-CCP > 0)
- bulling_start
- bulling_end
- gameon
- matchon
- gameshot
- matchshot
- matchcancel
- leg_{x}
- set_{x}
- busted
- 0-180
- c_2-c_170 (-PCC > 0)
- you_require (-PCC > 0)
- yr_2-yr_170 (-PCC > 0) [fallback for 'you_require']

### SINGLE-DART-SCORE (Argument -E = 1):

- 0-60

### SINGLE-DART-NAME (Argument -E = 2):

- bull
- bullseye
- 1-20
- s1-s20 [overrides: 1-20]
- double
- d1-d20 [overrides: double 1-20]
- triple
- t1-t20 [overrides: triple 1-20]
- outside
- m1-m20 [overrides: outside]

### SINGLE-DART-EFFECT (Argument -E = 3):

- effect_single 
- effect_singleinner [overrides: effect_single]
- effect_singleouter [overrides: effect_single]
- effect_bull [overrides: effect_single]
- effect_s1-effect_s20 [overrides: effect_single, effect_singleinner, effect_singleouter]
- effect_double
- effect_bullseye [overrides: effect_double]
- effect_d1-effect_d20 [overrides: effect_double]
- effect_triple
- effect_t1-effect_t20 [overrides: effect_triple]
- effect_outside
- effect_m1-effect_m20 [overrides: effect_outside]

### AMBIENT (Argument -A > 0.0):

- ambient_lobby_in
- ambient_lobby_out
- ambient_playerchange
- ambient_playerchange_{playername} [overrides: ambient_playerchange]
- ambient_gameon 
- ambient_gameon_{playername} [overrides: ambient_gameon]
- ambient_matchon
- ambient_matchon_{playername} [overrides: ambient_matchon]  
- ambient_gameshot
- ambient_gameshot_{playername} [overrides: ambient_gameshot]
- ambient_setshot
- ambient_setshot_{playername} [overrides: ambient_setshot] 
- ambient_matchshot
- ambient_matchshot_{playername} [overrides: ambient_matchshot]
- ambient_matchcancel
- ambient_noscore
- ambient_1more
- ambient_50more  
- ambient_100more 
- ambient_120more 
- ambient_150more 
- ambient_1-ambient_180 [overrides: ambient_Xmore]
- ambient_{any 3 darts combo, for example "t1s1d1"} [overrides: ambient_1-ambient_180]
- ambient_group_legendary
- ambient_group_perfect
- ambient_group_very_nice
- ambient_group_good
- ambient_group_normal
- ambient_checkout_call_limit
- ambient_bogey_number
- ambient_bogey_number_{bogey_number} [overrides: ambient_bogey_number]

### ATC (Around the clock)

- atc_target_hit
- atc_target_missed
- atc_target_next

### RTW (Round the world)

- rtw_target_hit_single
- rtw_target_hit_double
- rtw_target_hit_triple
- rtw_target_missed

### CONTROL

- control
- control_next [overrides: control]
- control_next_game [overrides: control]
- control_undo [overrides: control]
- control_ban_caller [overrides: control]
- control_change_caller [overrides: control]
- control_calibrate [overrides: control]
- control_dart_correction [overrides: control]
- control_dart_correction_1 [overrides: control, control_dart_correction]
- control_dart_correction_2 [overrides: control, control_dart_correction]
- control_dart_correction_3 [overrides: control, control_dart_correction]
