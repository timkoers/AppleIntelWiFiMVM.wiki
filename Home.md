# AppleIntelWiFiMVM

For the overview and installation instructions, see the main project page at https://github.com/ammulder/AppleIntelWiFiMVM/

## Development Blog

http://osxwifiport.blogspot.com/

## Development Notes

My current work is directed toward being able to fully initialize a network card.  That is to say, put it into a state where it could be operated, if there was anything there to give it commands.  After that, we'll look at things like telling it to scan for available networks, or telling it to connect to a network.

Here are a couple pages with notes on TODO's and progress.  Right now this all applies to the "Porting" branch.
* Specific [[Linux functions that need to be replaced|Linux API Calls]]
* The huge [[list of things that has to happen to start the driver|iwlwifi Startup]]
* The [[startup process for the new driver|AppleIntelWiFiMVM Startup]]

## References

* [Searchable Linux source](http://lxr.free-electrons.com/ident)
* [Searchable OS X kernel (xnu) source](http://fxr.watson.org/fxr/ident?v=xnu-2050.18.24) (or [browse latest source](http://www.opensource.apple.com/source/xnu/xnu-3248.20.55/))
* Some OS X docs:
    * [Kernel Programming Guide](https://developer.apple.com/library/mac/documentation/Darwin/Conceptual/KernelProgramming/vm/vm.html#//apple_ref/doc/uid/TP30000905-CH210-BEHJDFCA)
    * [IOKit Device Driver Guidelines](https://developer.apple.com/library/mac/documentation/DeviceDrivers/Conceptual/WritingDeviceDriver/Introduction/Intro.html#//apple_ref/doc/uid/TP30000694)
    * [Atomic operations](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man3/atomic.3.html)
* Currently-used [Linux 4.4.3 source for iwlwifi driver] (https://git.kernel.org/cgit/linux/kernel/git/stable/linux-stable.git/tree/drivers/net/wireless/iwlwifi?id=refs/tags/v4.4.3) (NOTE: 4.4.4 has [some minor changes](https://git.kernel.org/cgit/linux/kernel/git/stable/linux-stable.git/diff/drivers/net/wireless/iwlwifi/?id=v4.4.4&id2=v4.4.3&dt=2))
* [iwlwifi project home page](https://wireless.wiki.kernel.org/en/users/Drivers/iwlwifi), with links to current and latest firmware and etc.
* [Linux driver APIs](https://www.kernel.org/doc/htmldocs/device-drivers/index.html)
* Prior [BSD port from Linux 3.14.3](http://gitweb.dragonflybsd.org/dragonfly.git/tree/HEAD:/sys/dev/netif/iwm)
* Previous [port of the BSD 802.11 stack and a proof-of-concept driver](https://github.com/mercurysquad/) and [earlier documentation](http://cnds.eecs.jacobs-university.de/archive/bsc-2011-pvaibhav.pdf) (in PDF)