## How to write a unit test

Unit tests should be placed in the `test` subdirectory of either the `client` or `server` directory. The name should be the same as the file they test.

See `client/tests/chest.js` for an example.

### Boilerplate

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
