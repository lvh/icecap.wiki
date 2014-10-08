**Warning: this tutorial is a work in progress. See [#35](https://github.com/lvh/icecap/issues/35).**

# Deployment formats

## Security warning

Even though it is primarily shipped as a Docker container, it is recommended to run icecap on dedicated hardware. Security in the face of multi-tenancy is a *very* difficult problem, despite both [icecap](https://github.com/lvh/icecap/wiki/Security) and [Docker](https://docs.docker.com/articles/security/) making extensive efforts to mitigate it. Eventually, icecap has access to plan plaintexts. Container breaks [have happened before](http://blog.docker.com/2014/06/docker-container-breakout-proof-of-concept-exploit/), and it's reasonably likely they will happen again. While Docker does not recommend running non-trusted applications as root inside a container, any application is only a remote code execution vulnerability away from being a non-trusted application. In conclusion, we don't feel comfortable recommending running icecap in a multi-tenant environment. While this is definitely a very conservative approach, it feels appropriate for a highly security-sensitive application like icecap.

## Docker

The primary platform for running icecap is [Docker](https://www.docker.com/).

TODO: write how you actually deploy using docker

## Non-Docker platforms

The choice to use Docker as a primary platform is one of convenience. We would like to support other platforms as first-class deployment targets, particularly BSDs. Unfortunately, we currently lack time and expertise.

If you would like to try to run icecap on unsupported OSes, please share your findings! Keep in mind that the security warning above applies to all icecap installations, not just ones using Docker; please make sure to run icecap on dedicated hardware.

Fortunately, icecap does not need many components in order to work:

- OpenJDK 7 or 8
- [jnr-ffi](https://github.com/jnr/jnr-ffi), which relies on libffi
- [libsodium](https://github.com/jedisct1/libsodium) 1.0.0+ (in the FreeBSD ports tree as [`security/libsodium`](https://svnweb.freebsd.org/ports/head/security/libsodium/))

For more details, the Dockerfile can be a useful reference, even if you don't end up using Docker.