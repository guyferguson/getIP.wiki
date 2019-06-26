Welcome to the getIP wiki!

A simple app to keep a log of Network connection IP addresses.  When I moved to NBN (from ADLS), I lost a static IP, and I remote to home from my phone quite often, so I need to know the latest IP address for my home router.

First iteration of this app did a call to an external IP supplier (like whatsmyip) and wrote it to a file. However this would be forgotten to manually do, or the router would reboot and assign a new IP, so I needed the ability for the phone to identify when network had reconnected, adn get the new IP. 