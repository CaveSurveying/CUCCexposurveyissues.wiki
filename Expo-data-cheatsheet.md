### How to checkout the databases
Mercurial loser, tunneldata

Get expo loser data: Download and run TortoiseHG
Clone (or update) from the repository.
If you are using a mac you might have to do it with the command line, and then open it in the workbench

`hg clone ssh://expo@expo.survex.com/loser`

Do the same with tunneldata repository (which is also mercurial type).

### How to rsync the background images
Now you need to copy out the surveyscans, which are a vast set of binary files. First get the directory structure of the scans for all the years by getting a command window open in the directory containing the tunneldata directory and typing:

`rsync -av -f"+ */" -f"- *" expo@expo.survex.com:expofiles/surveyscans .`

Now you can selectively download by year, like this:

`rsync -av expo@expo.survex.com:expofiles/surveyscans/2017/ surveyscans/2017/`

Now you should be able to run tunnel and look at your data

(If you get a background image not loading, check the full file name for it; in case it starts with "expofiles/surveyscans" and delete the "expofiles" part of the file path)

For windows users, Julian and I couldn't get whole directories updated. Becka asked Wookey who said I could use "ftp or sftp or sshfs (is there a puttyfs?) or webdav, or the built-in 'remote files' thing on internet exporer (whch is relly
webdav). Or login and use wget or scp. There are lots of ways to move files on the internet. They should all work" ... but Julian said this would only do one file at a time. I ended up using a memory stick from people with Linux or Mac machines.

### How to Upload new/fixed survey scans

You can add files in and do it the other direction like so:

`rsync -av surveyscans/2017/ expo@expo.survex.com:expofiles/surveyscans/2017/`

If using windows, you will need to download and install pscp.exe to upload to expofiles. Put the .exe application somewhere useful, eg Desktop. Then perform this command from cmd window (after navigating to your desktop in the command window):

`pscp directory/directory/surveyscans/year/wallet/filename.jpg expo@expo.survex.com:expofiles/surveyscans/year/wallet`