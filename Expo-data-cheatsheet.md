**### How to checkout the databases**
Mercurial loser, tunneldata

Get expo loser data: Download and run TortoiseHG
Clone (or update) from the repository.
If you are using a mac you might have to do it with the command line, and then open it in the workbench

hg clone ssh://expo@expo.survex.com/loser

Do the same with tunneldata repository (which is also mercurial type).

**### How to rsync the background images**
Now you need to copy out the surveyscans, which are a vast set of binary files. First get the directory structure of the scans for all the years by getting a command window open in the directory containing the tunneldata directory and typing:

rsync -av -f"+ */" -f"- *" expo@expo.survex.com:expofiles/surveyscans .

Now you can selectively download by year, like this:

rsync -av expo@expo.survex.com:expofiles/surveyscans/2017/ surveyscans/2017/

Now you should be able to run tunnel and look at your data

(If you get a background image not loading, check the full file name for it; in case it starts with "expofiles/surveyscans" and delete the "expofiles" part of the file path)

### How to Upload new/fixed survey scans

You can add files in and do it the other direction like so:
rsync -av surveyscans/2017/ expo@expo.survex.com:expofiles/surveyscans/2017/