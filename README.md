# WebVTT
Conformance WebVTT File for Testing HLS Subtitle Playback Functionality
----
Use this Sample.vtt file to test your HLS player's conformance to the [WebVTT specifications](https://developer.mozilla.org/en-US/docs/Web/API/WebVTT_API/Web_Video_Text_Tracks_Format).
----
Throughout tests on `THEOplayer` and `Player by Omakase`, we found that the players:
- Ignored the custom `STYLE` blocks (especially affecting the functionality of the `<lang>` and `<v>` tags).
- Did not honour the inline timestamps.
