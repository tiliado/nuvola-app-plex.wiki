
This page describes issues that have not been fixed yet and require fixing a third-party library first.

* [Plex loading screen freeze](#plex-loading-screen-freeze)

Plex loading screen freeze
----------------------------------------------------------------------

* **Affected systems:** *Ubuntu 15.10 (Wily Werewolf)* and probably any distribution using **WebKitGTK 2.8.5**. 
* **Fixed in:** The issue seems not to occur in **WebKitGTK 2.10.6**
* **Recommendation:** Upgrade to WebKitGTK 2.10.6 or newer.
* **Bug reports:**  [tiliado/nuvola-app-plex#5](https://github.com/tiliado/nuvola-app-plex/issues/5).

Possible procedure to install WebKitGTK 2.10.6 (tested using Ubuntu 15.10):
```
sudo add-apt-repository ppa:webkit-team
sudo apt-get update
sudo apt-get dist-upgrade
```
