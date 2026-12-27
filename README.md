Signal-Server
=================

Documentation
-------------

Looking for protocol documentation? Check out the website!

https://signal.org/docs/

How to Build
------------

This project uses [FoundationDB](https://www.foundationdb.org/) and requires the FoundationDB client library to be installed on the host system. With that in place, the server can be built and tested with:

```shell script
$ ./mvnw clean test
```

Security
--------

Security issues should be sent to <a href=mailto:security@signal.org>security@signal.org</a>.

Help
----

We cannot provide direct technical support. Get help running this software in your own environment in our [unofficial community forum][community forum].

Cryptography Notice
-------------------

This distribution includes cryptographic software. The country in which you currently reside may have restrictions on the import, possession, use, and/or re-export to another country, of encryption software.
BEFORE using any encryption software, please check your country's laws, regulations and policies concerning the import, possession, or use, and re-export of encryption software, to see if this is permitted.
See <https://www.wassenaar.org/> for more information.

The U.S. Government Department of Commerce, Bureau of Industry and Security (BIS), has classified this software as Export Commodity Control Number (ECCN) 5D002.C.1, which includes information security software using or performing cryptographic functions with asymmetric algorithms.
The form and manner of this distribution makes it eligible for export under the License Exception ENC Technology Software Unrestricted (TSU) exception (see the BIS Export Administration Regulations, Section 740.13) for both object code and source code.

License
-------

Copyright 2013 Signal Messenger, LLC

Licensed under the GNU AGPLv3: https://www.gnu.org/licenses/agpl-3.0.html

[community forum]: https://community.signalusers.org


Self-hosting (this fork)
------------------------

See [SELF_HOSTING.md](SELF_HOSTING.md) for the full phone-only plan: what a live server needs (domain/TLS, DynamoDB, FoundationDB, Redis, S3/GCS storage, registration/SMS service, FCM/APN push, TURN), rough costs, and where the Molly Android and Signal Desktop clients must change to use a private server. Test dependencies are in deploy/docker-compose.yml, placeholder settings in deploy/.env.example, and a manual build check is in .github/workflows/build-check.yml. This server has no app UI/design; the UI is in the client apps. Original Signal credit and the AGPL-3.0 license remain unchanged, and no secrets belong in this repository.
