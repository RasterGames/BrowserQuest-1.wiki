## How to write a unit test

Unit tests should be placed in the `test` subdirectory of either the `client` or `server` directory. The name should be the same as the file they test.

See `client/tests/chest.js` for an example.

### Libraries

[Mocha](http://visionmedia.github.io/mocha/) is used as the unit testing framework.  
[Should.js](https://github.com/visionmedia/should.js/) is used as the assertion framework.  
[Sinon.js](http://sinonjs.org/) is used for spies, stubs, and mocks.  

Please use the BDD style when writing Mocha tests.

### Writing Tests

The following lines need to be added to the top of any unit test: 

    var requirejs = require('requirejs'),
        should = require('should'),
        sinon = require('sinon');
    var globals = new Object();

    requirejs.config({nodeRequire: require, baseUrl: 'js/'});

    requirejs(['lib/class', '../../shared/js/gametypes'], function(_Class, _Types) {
        globals.Class = _Class;
        globals.Types = _Types;
        global.window = globals
    });

**TODO:** Add an explanation of the above code.

In addition, the following code needs to be added underneath the `describe` statement:

    var <ClassName>;
    var self = this;

    beforeEach(function(done) {

        requirejs(['<FileName>'], function(_Module) {
            <ClassName> = _Module;
            self.<filename> = new <ClassName>(1);
            done();
        }); 
    }); 

Replace `<ClassName>` with the class that you are testing, and <FileName> with the filename you are testing, without the `.js` extension

### Running Tests

To run the entire test suite, run `make test` from the root of the project. This will run both the client and server tests.  

To watch a set of tests for changes, run `mocha -w` from the `client` or `server` directory.