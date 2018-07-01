# @dwdht/cli 

DHT Command CLI for storing key/value data in the BitTorrent mainline DHT. Relies on [BEP 44](http://www.bittorrent.org/beps/bep_0044.html) functionality to store arbitrary 1KB immutable or mutable metadata in the DHT itself.


## Usage

```
$ dhtcli put "greetings martian"
23bd9c8eefcd7f7bab73c148d4f025f5ed4ae669

$ dhtcli get 23bd9c8eefcd7f7bab73c148d4f025f5ed4ae669
greetings martian
```