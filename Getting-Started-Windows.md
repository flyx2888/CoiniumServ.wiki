### Requirements

- [git](http://msysgit.github.io/)
- [Visual Studio 2017 Community Edition](https://www.visualstudio.com/vs/community/)
- [.NET Framework 4.5 or higher](https://www.microsoft.com/net/) (included in Visual Studio 2017 Community Edition)


### Prerequisites

Download and install git.
Download and install Visual Studio 2017 Community Edition.


### Getting the sources

You can download the sources using git;

```bash
git clone https://github.com/flyx2888/CoiniumServ.git
cd CoiniumServ
```

### Building

Once you got the sources, you can compile on Windows using Visual Studio. First navigate to sources folder and open the CoiniumServ.sln file.

![](http://i.imgur.com/yjtgmTW.png)

Set build mode to either _Debug_ or _Release_ though you are advised to use **Release** mode for production environments. Use the Build ~ Build Solution (Ctrl+Shift+B) menu to start compiling the sources.

![](http://i.imgur.com/t3s9G7A.png)

You can find the executables in either bin\Release or bin\Debug folder (based on the mode you selected).

![](http://i.imgur.com/q3bKqN7.png)

Then you have to [configure](https://github.com/flyx2888/CoiniumServ/wiki/Configuration) the server to get it working.