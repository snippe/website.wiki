        var deferred = new $.Deferred();

        deferred.done(function (message) {
            console.log('done ' + message);
        });

        deferred.then(function (message) {
            console.log('then ' + message);
        });

        deferred.fail(function (message) {
            console.log('fail ' + message);
        });

Try using 
deferred.resolve("test");
done test
then test

deferred.state()
"resolved"

or

deferred.reject("test");
fail test

deferred.state()
"rejected"


***
