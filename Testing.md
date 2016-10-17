Testing
-------

The connect backend is tested using the pippo module `pippo-test` ([link](http://www.pippo.ro/doc/testing.html)).

There are some additional modules that are used to facilitate easier testing of expected behaviour.
 - Some API actions will send an email. It is possible to use a mock `MailClient`, such as `Mailbox` to capture and verify mails. 

Testing is done with mvn integration-test. It creates one neo4j community database that will be used for all the tests. Because of how maven handles tests, the test class names has to contain the letters "IT", and can't contain the letters "Test". 