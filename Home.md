Plex Media Server Version 0.9.15.2 works with Letmewatchthis.bundle, whereas the newer versions of the Plex server try but fail.  I believe Plex updates are geared to screw up the unofficial pulgins.  After reverting back to this older version, I still get promptfile constantly buffering because the server is forcing me to transcode.  I can once again get direct streams from promptfile links.  However, because LMWT pulls in the 720p, that server is their download link URL and it drops frames, stops and begins again with its feed as varified using URL in VLC.  If LMWT would allow retrieval of 480p as a settings option, then there would be no buffering and no more constant progress bars popping up.  I believe the code can be changed to this for all its web sites, and it would become fully useful again, if only just getting 480p streams.

Here is where I downloaded this version of Plex Media Server, as the Plex site was not co-oprotive with the process of getting older versions to download.  No surprise. Linked site and file is completely free of any viruses or malware/adware (I verified it): http://www.download.hr/download-plex-media-server.html

what you should do is copy your "Plug-ins" folder to your desktop before uninstalling your current version of Plex Media Server. Uninstall current version, and delete "Plex Media Server" folder from your appdata local on windows (Mac, no idea where it is?).  This will remove all stored "bad" data.

Install this older version and copy all the plugins from the folder you saved to desktop to the new "Plug-ins" folder of the media server.

Start the server and notice how fast it works now (once again) at transcoding.

On your TV plex app on TV, go to your name and down menu to settings and set video to 12 Mbps 1080p, "force" direct play, and audio to 4.1, and enable direct stream.

On Plex Media Serever (PMS) go to server setting and transcoder page set "Perfer faster encoding" and transcoder buffer to 100 (would like to think this helps, but logs say only slightly, as the server only streams what it wants, and my laptop can't transcode fast enough to provide steady playback on many streams.  Some streams play fine.  I believe it's the smaller sized files that stream okay, and the larger file sized streams do not.

NOW, if you do not get a direct stream and one that needs transcoded and you get buffering progress bar, pause play for like 10 minutes so the temp files fill up (get a sandwich or take a shower)... then hit play.  You'll still get another progress bar later on larger files with transcoding.  This is because the transcoder hates streams... it wants the whole video local but will put up with streams, but just barley.  The newer versions of Plex Media Server is even more disrespectful of streams that are not direct play.  The logs show slower transcoding, smaller size segments and no matter your setting for desired playback, speed is never helped to eliminate the slowness of transcoding streams.  I found that the source of the stream tells the transcoder how to process the stream, when it should be Plex that should ignore the server and simply attempt to play as per user settings.  It does not.  So, the transcode is set by online stream source even when the stream is direct play compatible with Plex.  LMWT should be able to override this with proper settings sent to the Plex server, but there is no such "default" setting made for the streams it finds.

So, request to upgrade LMWT are: allow selection of either 1080p, 720p, or 480p playback by finding both the web player link, and the download link that are usually 480p for web, and 720p for download URLs.  If web URL server says to transcode, LMWT should offer a "direct play" this file to every listing and provide Plex server with the needed commands to do so, and not pass on transcode commands from the web servers.

Good luck and have fun! ;)

User: Circles_of_Confusions a.k.a Craig