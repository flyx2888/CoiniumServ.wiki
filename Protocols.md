# Protocols

Pool servers and miner softwares support different mining-protocols. You can find an up to date list of them [here](https://en.bitcoin.it/wiki/Poolservers). Feel free to implement support for a protocol if CoiniumServ miss it.

## Getwork
* [Documentation](https://en.bitcoin.it/wiki/Getwork)
* [Developer's reference](https://github.com/sinisterchipmunk/bitpool/wiki/Bitcoin-Mining-Pool-Developer's-Reference)
* [Bitcointalk topic](https://bitcointalk.org/index.php?topic=51281.0)

## GetBlockTemplate
* [Documentation](https://en.bitcoin.it/wiki/Getblocktemplate)
* [BIP22 - blocktemplate](https://github.com/bitcoin/bips/blob/master/bip-0022.mediawiki)
* [BIP23 - blocktemplate extensions](https://github.com/bitcoin/bips/blob/master/bip-0023.mediawiki)

## Coin
* [Bitcoin Protocol Specification](https://en.bitcoin.it/wiki/Protocol_specification)

## Stratum
* [stratum mining](http://mining.bitcoin.cz/stratum-mining)
* [stratum protocol](https://www.btcguild.com/new_protocol.php) [\[mirror\]](https://github.com/CoiniumServ/CoiniumServ/wiki/Stratum-Protocol)
* [stratum platform](https://docs.google.com/document/d/17zHy1SUlhgtCMbypO8cHgpWH73V5iUQKk_0rWvMqSNs/edit?hl=en_US)
* [Full example data for scrypt Stratum-client](http://bitcoin.stackexchange.com/questions/22929/full-example-data-for-scrypt-stratum-client)
* [block headers](http://thedestitutedeveloper.blogspot.com.tr/2014/03/stratum-mining-block-headers-worked.html)
* [mining algorithm](https://litecointalk.org/index.php?topic=13775.0)
* [Is it possible for miners to know mining-address?](http://bitcoin.stackexchange.com/a/20547/8899)

##### Discussions
* https://bitcointalk.org/index.php?topic=108533.0
* https://bitcointalk.org/index.php?topic=557866.0
* https://bitcointalk.org/index.php?topic=557991.0
* https://bitcointalk.org/index.php?topic=55842.0

## XPT
* No official docs.
* In use by PrimeCoin/MemmoryCoin/BitShares based coins/pools.
* [Reference Implementation](https://github.com/jh000/xptProxy/blob/master/src/xptProxy/xptClient.cpp)

## Wireshark Dissector
* [Wireshark Dissector](https://github.com/lbotsch/wireshark-bitcoin)