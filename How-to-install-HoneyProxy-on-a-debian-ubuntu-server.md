Installing HoneyProxy is a simple process. Below, we'll go step by step on how to successfully install HoneyProxy.

The first thing to do is to install python-twisted by running the following.

`sudo apt-get install python-twisted`

After that is complete, we then need to install pip.

`sudo apt-get install python-pip`

Then we install the required libraries for HoneyProxy.

`sudo pip install pyOpenSSL pyasn1 Twisted Autobahn==0.6.5`

Now download the [latest release](http://honeyproxy.org/download/honeyproxy-latest.zip) or pick a [development snapshot](http://honeyproxy.org/download.html). In this demonstration, we will use the latest release.

`wget http://honeyproxy.org/download/honeyproxy-latest.zip`

Now install unzip.

`sudo apt-get install unzip`

Then unzip the .zip file.

`unzip honeyproxy-latest.zip`

Now we change to the directory where the python files are located...

`cd honeyproxy-latest`

And start it up.

`python honeyproxy.py --no-gui`

If successful, you should see details which includes but not limited to the web interface url, proxy port, and the websocket port.