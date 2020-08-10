## Subtitles
When using FFMPEG to convert and play media you may want to have subtitle support. 
***
**Changing the subtitles**

In the *Advanced Controls* section below the player, enter the url to your desired **VTT** subtitles.

![Change Subtitles](https://i.imgur.com/HleClJx.png)

**Don't have a place to host your VTT subtitles?**

1. Expose a subtitle directory within the static directory with a docker volume

```
-v /my/subtitles:/opt/app/static/subtitles
```

2. Place the subtitles in the specified directory 

3. Access your subtitles at `https://radium.website.com/subtitles/SUBS.vtt`

4. Set url under *Advanced Controls*

*Note: Admin privileges are required to use advanced controls.*