## qbittorrent theme pok v5.x update
<img width="1213" height="762" alt="pok5" src="https://github.com/user-attachments/assets/6aa6bda6-ec1d-45b4-b948-5a5fcc6e2b7c" />
Unofficial update to theme pok by superpok based on the theme s98-2-bw by red22_usr

[Original theme](https://www.deviantart.com/superpok/art/qbittorrent-theme-pok-976904221)
### Installing
Download one of the `.qbtheme` theme files from [Releases.](https://github.com/SmaugTD/qbittorrent-theme-pok-v5.x-update/releases/latest)  
Enable Menu → Tools → Options → Behavior → Interface → Use custom UI Theme and select the .qbtheme file  
Restart QBittorrent for the .qbtheme to take effect.

### Changes
* gray mouseover and active selection theme variant (tad more readable than the light blue, mouseover uses lighter gray)
* added selection color to progress bar row (otherwise draws a thin box in Windows with the system accent color)  
* turned on keyboard focus frame allColumnsShowFocus property (to get the progress bar selection to not have an inconsistent dotted border)  
* forced the black text/light blue selection color program-wide so the system theme colors wouldn't overwrite it
* assigned colors to "colored torrent states" optional setting

### To-Do
Theme has no icons for stalled, stopped or checking (stalledDL.svg, stalledUP.svg, stopped.svg, force-recheck.svg) so those use default icons.

### Editing
Qbittorrent 5.x can load themes unpacked by pointing to the ./src/config.json, so you can make your own edits without needing to pack it into a theme file with [RccExtended.](https://github.com/zedxxx/rccextended)
