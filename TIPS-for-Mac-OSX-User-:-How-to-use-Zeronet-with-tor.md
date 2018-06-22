# TIPS for Mac OSX User : How to use Zeronet with tor

Launch :

`python start.py --tor always --tor_proxy 127.0.0.1:9150 --tor_controller 127.0.0.1:9151`

Launch in my environment:

`/Applications/ZeroNet.app/Contents/MacOS/Zeronet --tor always --tor_proxy 127.0.0.1:9150 --tor_controller 127.0.0.1:9151`

TorBrowser Setting :
Preferences > Advanced > Network > Connection 
  > Manual proxy configlation:
    >SOCKS Host: 127.0.0.1 port:9150
  > No Proxy for: http://127.0.0.1:43110/24

![Tor Browser Setting Screen shot](https://raw.githubusercontent.com/termisc/blog/master/post_25_Screen_Shot_2018-06-19_at_18.54.33.jpg)



Perhaps, When when our site in tor, it is easy to access from RPC   .