Getting started
===============

This is a very brief guide to getting the connect backend up and running. For more information please head over to [read-the-docs](http://serpconnect.rtfd.io).

Dependencies
------------
Please make sure that these dependencies are installed.
 - maven version ~3
 - java sdk version ~1.8
 - neo4j version ~2.6

Setup neo4j
-----------
A common problem is that a new neo4j installation requires a password change. So after installing (or downloading) neo4j, run the server (e.g. `neo4j-X.Y.Z/bin/neo4j start`) and browse to `localhost:7474`, where you will be prompted for new credentials. **Remember these credentials.**

Clone
-----
Download this repository, preferably with some SCM program (e.g. git).
 - git: `git clone https://github.com/emenlu/connect`

Config
------
The connect backend is built on java8 and [pippo](http://pippo.ro). Pippo allows configuration from a file located in `src/main/resources/conf/application.properties`.

**Update the neo4j authentication credentials.** (`neo4j.username` and `neo4j.password`)

If you changed the http port of neo4j, also update the `neo4j.host` property.

Email templates are located in `src/main/resources/conf/messages_en.properties`.

Verify
------
It's a good idea to test that everything works before running:

 - Shut down your local neo4j server.
 - Run `mvn verify` in the connect folder. This will run all integration tests (<5 min).
 - All tests should pass.

The reason for shutting down your local neo4j server is simple - connect uses an included version for testing purposes (only).

Develop
-------
Run the backend in `dev` mode with: `mvn compile exec:java -Dpippo.mode=dev`

FUC
---

Here are some **f**requently **u**sed **c**ommands:
 - run in dev mode: `mvn exec:java -Dpippo.mode=dev`
 - run in prod mode: `mvn exec:java`
 - when in doubt: `mvn clean`
