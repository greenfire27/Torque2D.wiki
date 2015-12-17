# Introduction
In Torque2D audio is handled by OpenAL.  To use an audio file you have to first create an Audio Asset which is explain in a different section of the wiki.  There are a number of global audio functions that allow you to completely control OpenAL.  However, the average user will probably only need the most basic functions to start and stop an audio file.

# Basic Usage
Once you’ve created an Audio Asset, playing the asset takes a single function call.

    %music = alxPlay(“MyMod:ActionMusic”);

This example would start the audio asset called ActionMusic which was loaded in MyMod.  The return value is a handle that we can use to call additional functions that will have an impact on the audio.  If the handle is 0 then something went wrong.

We can stop the audio file by using the handle in the stop function.

    alxStop(%music);

If you’d rather stop all audio or you don’t have the needed handle you can use the stop all function.

    alxStopAll();

If you only want to temporarily stop the audio and then resume it again at the same place you can use the pause and unpause functions.

    alxPause(%music);
    alxUnpause(%music);

Finally, you can determine if an audio file is playing.

    alxIsPlaying(%music);

This will return 1 or true if the audio is playing and 0 or false if the audio is not playing.

# Channels
Understanding how channels work is a major part of using audio.  If you’ve done much with audio with is probably worth skipping, but if you’re completely new at working with audio then there are some basic things here that you’ll want to understand.

First, channels control volume.  There are 32 channels total (0 – 31) and each has its own volume.  Creating as audio asset with a channel and a volume will set the volume on that channel.  This will affect the volume of all audio files that play on that channel.  So if two audio assets have the same channel and competing volumes then one of the assets will win out and both assets will play at the same volume.

Next, you can change the volume of a channel directly, which might prove to be less confusing and avoid problems.  You can get or set the volume of a channel like so.

    alxSetChannelVolume(0, 0.7);
    %volume = alxGetChannelVolume(1);

A simple and common set up would be to use one channel for music and another for sound effects.  Your game can then allow the player to control these two volumes separately.

# Sound API
The following is a list of the most useful audio functions with descriptions.

## alxPlay(audioAssetID)
Plays the audio asset and returns a handle or 0 on error.
## alxIsPlaying(handle)
Returns true if the sound given by the handle is playing and false if not.
## alxStop(handle)
Stops the currently playing sound that is given by the handle.
## alxStopAll()
Stops all currently playing sounds.
## alxPause(handle)
Pauses the currently playing sound that is given by the handle.
## alxUnpause(handle)
Resumes the paused sound that is given by the handle.
## alxGetAudioLength(audioAssetID)
Returns the length of the audio asset in milliseconds.
## alxGetStreamDuration(handle)
Returns the length in seconds of the sound given by the handle or -1 on error.
## alxGetStreamPosition(handle)
Returns a value between 0 and 1 that represents the percent of the audio that has been played for the sound given by the handle or -1 on error.
## alxGetChannelVolume(channelID)
Returns a value between 0 and 1 that represents the volume for the given channel.
## alxSetChannelVolume(channelID, volume)
Sets the volume for the given channel to a volume between 0 and 1.
## OpenALInitDriver()
Initializes the OpenAL driver and returns true on success.
## OpenALShutdownDriver()
Closes the OpenAL driver.  No sound functions can be called until it is initialized again.

## Advanced API
These additional functions give more control over the audio environment, allowing you to control things like reverb and implement 3D sound (or 2D in this case).  Their use is beyond the scope of this guide but they’re listed here for completeness.

* alGetListener3f(ALEnum)
* alGetListeneri(ALEnum)
* alGetString(ALEnum)
* alListener3f(ALEnum, x, y, z)
* alxCreateSource(audioAssetID)
* alxGetListenerf(ALEnum)
* alxGetSource3f(handle, ALEnum)
* alxGetSourcef(handle, ALEnum)
* alxGetSourcei(handle, ALEnum)
* alxGetListenerf(ALEnum, value)
* alxSource3f(handle, ALEnum, x, y, z)
* alxSourcef(handle, ALEnum, value)
* alxSourcei(handle, ALEnum, value)
