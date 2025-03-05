# FAQ

## App has strange behaviour / got an error message

- Enable debug ('-DEB "1"') to display more information about a problem.
- If you don't know how to solve a problem, have a look below.

## failed keycloakauthentication Error (401 invalid_grant)

- Disable Two-Factor-Auth (2FA).
- Make sure your email-address ist correct.
- Make sure your password ist correct. (Else: try to change your password)

## Can not play sound for sound-file-key 'X' -> Ignore this or check existance; otherwise convert your file appropriate

This is NOT automatically an error. It just informs you about a missing sound-file-key.
If you wish to hear that missing sound-file-key, make sure the audio file exists.
If you rename any of your sound-files while the application is running you need to restart the application to apply changes.

## Sound is not playing?!

- Check if the filename exists on your drive
- Check that the filename is a supported [Sound-file-key](https://github.com/lbormann/darts-caller/wiki/03.-Voice-Packs#sound-file-keys)
- Sometimes there are sounds that are not playable. In this case you can convert that sound-file with the help of an additional program like (https://www.heise.de/download/product/mp3-quality-modifier-66202) Make sure you configurate 44100HZ, Stereo.
- Check the console output: in case you do not receive any messages (only 'Receiving live information from ..') -> you should check the given Board-ID (-B) for correctness.

## I don't like sound X of voice-pack Y

EVERY sound-file is optional! If you don't like a specific sound just delete it! The application can even function with no files at all.

## I don't like voice-pack X

There are multiple ways to ban an undesired voice-pack:

- Option 1) Visit web-caller and press "Ban Caller!"
- Option 2) Delete ALL audio-files of voice-pack-folder.
- Option 3) use [darts-voice](https://github.com/lbormann/darts-voice).

All options forcing the application to either download files again nor using a voice-pack for calling.
If you wish to revoke a ban, open 'banned.txt' and remove the line from the list.

## App starts and stops immediately?!

Start application out of terminal to check whats going on.

## Sound does not match up calls?!
Try https://www.audacity.de/ to modify your sound-files.

## Where can I download additional sounds?

- https://www.101soundboards.com/
- https://freesound.org
- https://www.zapsplat.com
- https://mixkit.co/free-sound-effects/hit/

