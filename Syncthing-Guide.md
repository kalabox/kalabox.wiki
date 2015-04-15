[Syncthing](https://syncthing.net/) is also currently in development and can sometimes experience unexpected issues. Here is a list of some of the most commonly asked questions and resolutions for now. 

1. [What is the current status of my sync?](#what-is-the-current-status-of-my-sync)
2. [My sync seems to be stuck, how do i unstuck it?](#my-sync-seems-to-be-stuck-how-do-i-unstuck-it)

## What is the current status of my sync?

You can check on the current status of your sync by loading up the syncthing GUI. Generally files move over fairly quickly during development but if you are doing an initial `kbox git clone` or `kbox rsync` it can take a bit depending on the size of your import. 

Navigate to either your local syncthing GUI or the one inside Kalabox by going to one or both of the following locations in your browser

```
127.0.0.1:60008 # Local
10.13.37.42/43:60008 # Kalabox
```

You should see blue text on a device or folder indicating that a sync is in progress. You will also see the percentage complete. As an FYI having the GUI open does slow down syncthing performance so after you check your sync you might want to close it down and check back later.

Once you see all green text you should be good to go!

## My sync seems to be stuck, how do i unstuck it?

If you have altered a file and it doesn't seem to be showing up in your app or site you should first check the status of your sync by reading "What is the current status of my sync?". 

If you see any errors or warnings your best resolution is to restart syncthing on both ends. You can do this by clicking on the little gear icon on the top right of the GUI. If you see a file queued up for sync that doesn't appear to be syncing it might be best to restart in this case as well.