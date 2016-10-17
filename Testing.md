Testing
-------

The connect backend is tested using the pippo module `pippo-test` ([link](http://www.pippo.ro/doc/testing.html)).

There are some additional modules that are used to facilitate easier testing of expected behaviour.
 - Some API actions will send an email. It is possible to use a mock `MailClient`, such as `Mailbox` to capture and verify mails. 

Tests can be run by executing `mvn verify`. It creates one neo4j (community) database during the `pre-integration-test` phase that will be used for all the tests. Because of how maven handles tests, the test class names has to contain the letters "IT" (integration test), and can't contain the letters "Test" (unit test). Specifically, unit tests can't access a neo4j database.