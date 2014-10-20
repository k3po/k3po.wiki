Use a new "define" section before the first accept or connect for default property values.

    define "location" tcp://localhost:8000
    define "random"   ${namespace:function()}
    
    accept ${location}
    accepted
    connected
    read ${random}
    close
    closed
    
    connect ${location}
    connected
    write ${random}
    closed

The intention is to let these properties be overridden from a given integration test as necessary.