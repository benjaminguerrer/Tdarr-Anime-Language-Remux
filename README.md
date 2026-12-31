# TDARR ANIME LANGUAGE REMUX FLOW
We all know anime releases are not really standardized in their .mkv track construction. This Tdarr flows assumes a traditional anime watcher from the west's main watching experience: watching subs, not dubs. The goal is to achieve the best way to do that without practically touching the original file to maintain it's integrity.

The Tdarr flow auto tags as default the audio track with the most likely original language, in hierarchical order (Japanese > Chinese > Korean), and unsets default from all other audio tracks. Then, for the subtitles can of worms, I opted for setting the default sub track to the first English track that does NOT include any form of Signs/Songs verbiage in their track name, and setting the Signs/Songs track, if there is one, as "Forced".

It also has code to work around the ffmpeg bug that, for some reason, makes ffmpeg interpret image attachments as video tracks when remuxing. The two CLI's at the end are meant to extract the cover image and reattach it properly as it was to the file, only in the case that there was a cover image in the first place, and that it got mislabeled during remuxing and was not originally counted as video track. That has been the most troublesome bug and it's still not perfect. If anyone has improvements, feel free to share them. It's all to try to keep the original file's integrity as much as possible.

I used AI extensively in the making of this, as I am not a coder, but could not find any other tool online for automating the fixes I desperately needed for my media library.

## Installation

Just copy the text and paste it into the import JSON option inside the Flow section in Tdarr.

It has a couple of Require Review nodes before overwriting the original file, for safety, but feel free to remove them.
