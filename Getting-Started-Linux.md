# Requirements

* [mono](http://www.mono-project.com/) __3.10.x+__
* git

### Mono

Follow the instructions over [here](http://www.mono-project.com/download/#download-lin) to install mono on your system.

### Getting the sources

Once you have mono installed, you can download the sources using git;

```bash
git clone https://github.com/flyx2888/CoiniumServ.git
cd CoiniumServ
```

### Building

Then you can compile the sources using;

```bash
xbuild CoiniumServ.sln /p:Configuration="Release"
```