> these will be add-ons, tips, and further complex configuration that does not tie itself to one specific wiki topic, and is not guaranteed to be constant moving forward; expect the info on this page to change more frequently than the rest of the wiki

# steam audio
VRChat released their `Steam Audio Beta` branch of the game as they integrate the official [Steam Audio](https://valvesoftware.github.io/steam-audio/) modules over time; STIR is compatible and **it is recommended to configure the Steam Audio components for your project alongside it** - the two are direct beneficiaries of each other and STIR aims to remain compatible going forward

here's a short rundown on how to integrate Steam Audio:
1. grab and import the latest [Unity plugin for Steam Audio](https://valvesoftware.github.io/steam-audio/downloads.html)
> the importable UnityPackage should be within the `/unity/` folder
2. locate (or add) an `Audio Source`
3. add a `Steam Audio Source` component to it
> it should be noted, as stated above, that VRChat is merging Steam Audio features with the game **over time** and most of the component's features **do not work right now**

from limited testing, we've found `Directivity` and `Attenuation` to function as expected

![image](https://github.com/user-attachments/assets/dc142525-1f64-4b6f-bef0-086b2554619a)

a red ellipsoid gizmo should appear on the affected `Audio Source` when `Directivity` is enabled

for further configuration info on these parameters, [refer to the official documentation for the component](https://valvesoftware.github.io/steam-audio/doc/unity/source.html)