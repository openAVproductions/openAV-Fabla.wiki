Welcome to the Fabla wiki!

You probably want to look at http://openavproductions.com/fabla.
If you are actually here to discuss new features for Fabla 2.0, then you're in the right place!

# Fabla 2.0 Road Map
This section details the accepted ideas for Fabla 2.0. If you wish to discuss ideas, please post at https://github.com/harryhaaren/openAV-Fabla/issues/36 : I recieve email notification of posts, and will respond in a timely manner.

## Features
- 16 pads, 4 banks
- Easy preview / load of samples / drag-drop from file browser
- Loads "drum-loop" samples, with auto-slicing (aubio onset?)
- LV2 requiredFeature state:makePath; for portable presets

### Pad Features
- FX per sample
  - 2x Filter (Switchable High/Low/Band-pass with Resonance)
  - Bitcrushing, Samplerate reduction
  - Distortion 
- FX *send* for Reverb / Delay busses
- Velocity -> Filter Cutoff ([details](https://github.com/harryhaaren/openAV-Fabla/issues/36#issuecomment-65944670))
- Stereo and Mono samples
- Multi-sampled
  - Velocity layers
  - Round robin triggering
- Repitch playback (using resampling)
- Mute groups
- Trigger modes( play-to-end, note-off )
- Adjustable start time
- Renaming pads / Samples (or smarter presentation of names)
- Retrigger ([Refactor style](https://cloud.githubusercontent.com/assets/106664/5331813/dfe8f690-7e32-11e4-88ad-ff2baae1f8ad.png))

### Master features
- FX
  - Reverb (each sample has a "send" dial for the reverb, and the reverb is wet-only)
  - Delay (send dial)

#### Wishlist
- Entire UI resizes: this can be a bit tricky, but perhaps. I'll check it out.
- Ring Modulation: [see here for details](https://github.com/harryhaaren/openAV-Fabla/issues/36#issuecomment-65942480)