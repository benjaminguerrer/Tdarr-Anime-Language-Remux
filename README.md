# TDARR ANIME LANGUAGE REMUX FLOW
We all know anime releases are not really standardized in their .mkv track construction. This Tdarr flows assumes a traditional anime watcher from the west's main watching experience: watching subs, not dubs. The goal is to achieve the best way to do that without practically touching the original file to maintain it's integrity.

The Tdarr flow auto tags as default the audio track with the most likely original language, in hierarchical order (Japanese > Chinese > Korean), and unsets default from all other audio tracks. Then, for the subtitles can of worms, I opted for setting the default sub track to the first English track that does NOT include any form of Signs/Songs verbiage in their track name, and setting the Signs/Songs track, if there is one, as "Forced".

In the releases you'll find two versions, one OldMethod and another MkvPropEdit. The MkvPropEdit method is the latest and better method, since it only changes the flags of the video, but only works on .mkv files. The OlderMethod is not perfect, but it works on anything you throw at it because it uses ffmpeg. OldMethod I consider deprecated and frozen on v1.3.1 until further notice, while MkvPropEdit I would consider feature complete already, and really just does what I needed it to do perfectly.

The OldMethod is quirky because it has to work around an ffmpeg bug that, for some reason when remuxing, interprets image attachments (like covers) as video tracks. The two CLI's at the end of the OldMethod Flow are meant to extract the cover image and reattach it propperly as it was to the file, only in the case that there was a cover image in the first place, and that it got mislabeled during remuxing and was not originally counted as video track. That has been the most troublesome bug and it's still not perfect. If anyone has improvements, feel free to share them. It's all in an effort to try to keep the original file's integrity as much as possible, which the MkvPropEdit Flow already achieves and I strongly suggest it, since it gets 100.0% compression ratio. Still, I leave OldMethod for compatibility purposes.

I used AI extensively in the making of this, as I am not a coder, but could not find any other tool online for automating the fixes I desperately needed for my media library.

## New in v2.2
Turbo version added. It works directly over your original media files without a cached buffer. Extremely fast (processing time sub 30secs per file no matter the size, since it's just metadata editing) but could be dangerous in case something goes wrong. Doubt there'll be any big error, and whatever may happen could be reverted exactly to the previous state, since it's just editing the track's tag, but still, use at your own risk. 

## New in v2.1
Better Sign/Song/Forced parsing logic.

Added a Fast version, that has the same logic but relies only on the filename to check and write to SkipList; the Best version behaves as it did previously, by basing checks and writes to SkipList on file hash. 

The Fast version  is exponentially faster, but could end up requeueing files if you constantly manage renames or reorganize your library often. Still, fast takes on average 3 minutes per file, while best can get up to 20-40 minutes if the node gets too saturated with multiple files hashing, but it's more precise handling files.

Now your bottleneck is your disk R/W speeds.

## Installation

Just open the .txt file with Notepad, or similar word processors, and copy the text and paste it into the import JSON option inside the Flow section in Tdarr.

It has a couple of Require Review nodes before overwriting the original file, for safety, but feel free to remove them.
