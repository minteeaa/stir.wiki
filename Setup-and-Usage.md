# installing STIR
1. grab the latest [release](https://github.com/minteeaa/stir/releases)
2. locate and open your OBS installation directory
3. drag and drop (or extract) the `obs-plugins` folder from the release into the installation directory 
> there should be an existing `obs-plugins` folder present, this is normal; you're just merging the two
4. launch OBS

# using STIR
> [!NOTE]
> it is recommended to create a new OBS profile for STIR - these settings will not be handled correctly on a non-STIR video player

1. the `channels` under the `Audio` tab of your settings should be set to `5.1` - STIR will not enable itself otherwise

![{6A60F884-2332-403E-AF0A-D6C5D3A25D49}](https://github.com/user-attachments/assets/5c71d47f-a513-4112-9cc3-806afedae026)

2. select any stereo audio source in your scene and add STIR as a `filter`
> currently, only `stereo` (2-channel) sources are supported; this may change in the future
3. add a new `source` to your scene - STIR will have registered a new source type called `stir_output`

![{268DBD77-4011-44B2-91B2-9A13419F12AC}](https://github.com/user-attachments/assets/0e19a1b0-2c9e-4879-8c4e-28563423f496)

4. given the option, **add an existing source** and select the option that matches the name of the source STIR is applied to

![{D9D2AD38-610F-47A9-AE1C-A76876D85418}](https://github.com/user-attachments/assets/0ce5f960-45c2-469b-b4fe-dc7a3cde8670)

# post-setup (+ troubleshooting)
STIR should now be applied and working; any modifications to the filter UI will update immediately to the source

***

### audio bitrate
you may find the default audio bitrate (`320`) is low and sounds compressed in VRChat; to remedy this, set the audio bitrate of the Track STIR uses to something larger (`800` is recommended)

![image](https://github.com/user-attachments/assets/1cc974c9-44f6-4a84-b67a-7b04f98eef82)

> [!IMPORTANT]  
> when streaming into VRChat at Track bitrates higher than `320` using VRCDN, do **not** use RTSPT or RTMP; use MPEG-TS

***

### sources
it is advised to mute the input source in the Audio Mixer to prevent overlapping input - the source will still output to STIR when muted in OBS

![{853FA2C4-B8E3-49E4-891D-86335B6C0482}](https://github.com/user-attachments/assets/97179a5b-78af-44a7-9776-ccd3dadc21f8)

***

### tracks
by default, the STIR source is set to output audio on `Track 1`, this will be customizable in the future, but for now make sure to double check the track configuration