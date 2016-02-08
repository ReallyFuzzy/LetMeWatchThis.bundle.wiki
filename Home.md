Plex Media Server Version 0.9.15.2 works with Letmewatchthis.bundle, whereas the newer versions of the Plex server try but fail.  I believe Plex updates are geared to screw up the unofficial pulgins.  After reverting back to this older version, I no longer get promptfile constantly buffering because the server is forcing me to transcode.  I can once again get direct streams from promptfile links.  Have not tried others yet, but suspect some of the "non-functioning" links will function now, instead of just one with transcoding that is problematic in operation. Clearly Plex Media Server is working towards limiting what the server will pass on to the TV.

Here is where I downloaded this version of Plex Media Server, as the Plex site was not co-oprotive with the process of getting older versions to download.  No surprise. Linked site and file is completely free of any viruses or malware/adware (I verified it): http://www.download.hr/download-plex-media-server.html

what you should do is copy your "Plug-ins" folder to your desktop before uninstalling your current version of Plex Media Server. Uninstall current version, and delete "Plex Media Server" folder from your appdata local on windows (Mac, no idea where it is?).  This will remove all stored "bad" data.

Install this older version and copy all the plugins from the folder you saved to desktop to the new "Plug-ins" folder of the media server.

Start the server and notice how fast it works now (once again).

On your TV plex app on TV, go to your name and down menu to settings and set video to <s>"original"</s> 12 Mbps 1080p, "force" direct play, and audio to 4.1, and enable direct stream.

On Plex Media Serever (PMS) go to server setting and transcoder page set "Perfer faster encoding" and transcoder buffer to 100.

NOW, if you do not get a direct stream and one that needs transcoded and you get buffering progress bar, pause play back for like 10 minutes so the temp files fill up (get a sandwich or take a shower)... then hit play.  This is because the transcoder hates streams... it wants the whole video local but will put up with streams, but just barley.  The newer versions of Plex Media Server are even more disrespectful of streams that are not direct play.

Good luck and have fun, but remember the only way to speed up streaming playback after reverting to an older server is to have a computer that will push the transcoder to its limits, but also the stream needs to be hell-ash-ish-ly fast, which most are not.  So, really its down to slow streams of less than 10 Gbps, and all streams are less than this from what I see (unless local stream file).

User: Circles_of_Confusions a.k.a Craig