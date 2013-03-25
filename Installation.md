Note: The general installations instructions are at http://honeyproxy.org/#quickstart
This page only covers some quirks.

## Install HoneyProxy on older versions of Ubuntu.
###Make sure that you are using pyOpenSSL 0.13 or later
<pre>
>>> import OpenSSL
>>> print OpenSSL.__version__
</pre>
<pre>
sudo apt-get build-dep python-openssl
sudo pip install --upgrade pyOpenSSL
</pre>
###Make sure that you are using pyasn1 0.1.2 or later
<pre>
>>> import pyasn1
>>> print pyasn1.__version__
</pre>
<pre>
sudo pip install --upgrade pyasn1
</pre>