You can support the development of this project with direct donations;

* BTC: `3H1Bg5pYJCX262spwyinkiQXzvh1bQuSLZ`
* BCH: `1FSfdMCH3z6hY8ELB3tDiZfpoKTZQ3Sq6y`
* ETH: `0xa31d781583c5dc2a4551f465092949174bac1871`
* LTC: `MPv7LseAAWLXNXujvrRiNF8Bbx7DtJKx5J`
* ZEC: `t1RH29LN5reAmiE3j6tNdRpfsCC7CJpUn8M`
* DASH: `Xr43BZo5yvGoHr98coskkYc4SioYwR1okw`

Additionally when configuring a pool, you can setup an automatic donation percentage for dispersal to the project itself. You can achieve this by adding an entry to rewards section in [pool configuration file](https://github.com/flyx2888/CoiniumServ/blob/develop/config/pools/advanced-example.json#L54).

**Example bitcoin configuration**
```
"rewards":  [
        {"1MYw5bF2cQSq7Ap9jiJpPNvhmFJXp76ncQ": 1},   // %1 goes to pool-operator
        {"3H1Bg5pYJCX262spwyinkiQXzvh1bQuSLZ": 0.5}, // %0.5 goes to CoiniumServ project as donation
    ],
```

**Example litecoin configuration**
```
"rewards":  [
        {"LVgUMYBKfNVr9XMpDWKCv4NzdKV6yYBSrk": 1},   // %1 goes to pool-operator
        {"MPv7LseAAWLXNXujvrRiNF8Bbx7DtJKx5J": 0.5}, // %0.5 goes to CoiniumServ project as donation
    ],
```

If you require a specific coin address for your donations, please let us know so that we can create one. Thank you for your support.