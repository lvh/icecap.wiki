**Warning: this tutorial is a work in progress. See [#27](https://github.com/lvh/icecap/issues/27).**

If you couldn't complete this tutorial for whatever reason, that's a bug. Please [file an issue](https://github.com/lvh/icecap/issues/new)!

# Goals

In this tutorial, we'll:

* Create a capability that makes an HTTP request
* Create a capability that references a different capability
* Revoke a capability

# Prerequisites

This tutorial assumes you have:

* A running icecap installation.
* An HTTP server you can make requests to, and preferably see the logs of (so that you can verify that your capabilities are doing something)

If you don't, it's easy to set both of these up, provided you have [fig](http://www.fig.sh/) installed.