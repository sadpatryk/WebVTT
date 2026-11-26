# WebVTT
Conformance WebVTT File for Testing HLS Subtitle Playback Functionality
----
Use this Sample.vtt file to test your HLS player's conformance to the [WebVTT specifications](https://developer.mozilla.org/en-US/docs/Web/API/WebVTT_API/Web_Video_Text_Tracks_Format).
----
Throughout tests on `THEOplayer` and `Player by Omakase`, we found that the players:
- Ignored the custom `STYLE` blocks (especially affecting the functionality of the `<lang>` and `<v>` tags).
- Struggled with the `vertical:rl line:-1` Japanese display.
- Did not honour the inline timestamps.

The `REGION` functionality was not verified, as Firefox and Safari support is out of scope.
