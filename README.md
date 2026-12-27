# GXkeyLight
GXkeyLight - Superior Chroma Keyer for OBS

<img width="500" height="239" alt="GXkeyLight" src="https://github.com/user-attachments/assets/dd0ca8bd-0975-4961-bf48-236c834433db" />

GXkeyLight seeks to address the need for a better greenscreen keyer in OBS, especially for lower resolution and lower quality video from older cameras or phones being used to stream or capture video with. GXkeyLight mimics the image processing math and the plug-in mechanics of the legacy keylight plugin by the foundry from old school vfx pipelines, which was always good at keying crappy footage quickly and easily. That's what this plugin is meant to do, just drop it on a sort of well lit (or not) greenscreen shot and run down through the sliders to tweak everything and get a good key. Helpful since no one like a jittery green screen shot and streamers shouldn't have to think too much about this detail for too long.

<img width="564" height="241" alt="GXkeyLight_compareImg" src="https://github.com/user-attachments/assets/44ed5571-e937-439c-8b46-ba02fe9bd917" />

Smoother, more accurate keying, proper spillmattes, edgemattes, lightwrapping, etc.. in one easy effect!

Notes:
- Screen Balance should be around 50 for green screens and 95 for blue screens
- Use Despill Bias if green/blue tint remains on skin tones or edges. Remember to use colors that counter-act the spill! (green greys out red, orange greys out blue, warms & cools)
- Don't use too much lightwrap..

This .effect file is meant to be used with Exeldro's fantastic OBS-shaderfilter. <a href="https://github.com/exeldro/obs-shaderfilter/releases">-OBSshaderfilter installers here-</a> Simply extract to obs-shaderfilter's examples folder to easily load the .effect filter from file into a new User-defined shader.

Hope this helps you!

-graveyard
