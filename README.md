# TDARR ANIME LANGUAGE REMUX FLOW
We all know anime releases are not really standarized in their .mkv track construction. This Tdarr flows assumes a traditional anime watcher from the west's main watching experience: watching subs not dubs. The Tdarr flow auto tags as default the audio track with the most likely original language, in hierarchichal order (Japanese > Chinese > Korean), and unsets default from all other audio tracks. Then, for the subtitles can of worms I opted for setting as default sub track the first english track that does NOT include any form of Signs/Songs verbiage in their track name, and setting the Signs/Songs track, if there is one, as "Forced".

I used AI extensively in the making of this, as I am not a coder, but could not find any other tool online for automating the fixes I needed.

Just copy the text and paste it into the import JSON option inside the Flow section in Tdarr.