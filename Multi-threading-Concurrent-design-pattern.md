HTML5 brings the concept of web worker and allows to set a multi-threading environment.

Web worker are dedicated ressources which can run in parrallel of the main script.

The fondamental difference with the concept of thread in standard Jav or c environment is web worker ressources are not shared between the main script and the contextual workers which means workers cannot access objects of the browser context as the DOM, navigator...

The main script communicates with the contextual workers using messages.

OODK provides tools to implements to handle workers: the Thread class as well as the SynchronizedObject utility class.

As communication is based on message exchange, the OODK Thread works with Event API to handle interactions between the thread and its context.

Only dedicated worker are supported by OODK, share worker is not yet supported.

The following code snippet is a very basic example how the main script creates threads and give them some works to do.

          // main script, give job to do to threads
          OODK(function($, _){

            // import the Thread utility class
            $.import('{oodk}/foundation/utility/Thread');

            $.implements(OODK.foundation.EventListener).class(function ThreadListener($, µ, _){

                $.private(function __processEvent(evt){

                  var thread = evt.getTarget();

                  if(evt.getType() === 'thread.ready'){

                    // send as custom parameter of the message the number to count
                    thread.send('thread.countRequest', 10);

                  }if(evt.getType() === 'thread.countResponse'){

                    $.log('result of the count for thread ' + thread.getName() + ' is ' + evt.getData(), 'main');

                  }
                });
            });

            var tl = $.new(_.ThreadListener);

            // instantiate a thread
            // thread is now in state NEW but not yet active
            // web worker works must be excuted in a separate file,
            // and specified in OODK during the instantiation 
            var t1 = $.new(OODK.foundation.util.Thread, 'myThread.js');

            // bind event thread.ready, this event is triggered when the thread
            // is started 
            $.on(t1, 'thread.ready', tl);

            // bind this when the thread has terminated its job of counting
            $.on(t1, 'thread.countResponse', tl);

            var t2 = $.new(OODK.foundation.util.Thread, 'myThread.js');

            $.on(t2, 'thread.ready', tl);

            $.on(t2, 'thread.countResponse', tl);

            // activate threads
            t1.start();
            t2.start();
            
          });

          // implementation of the thread, located in myThread.js
          OODK(function($, _){

              $.implements(OODK.foundation.EventListener).class(function DedicatedThreadListener($, µ, _){

                $.protected(function __processEvent(evt){

                  if(evt.getType() == 'thread.countRequest'){
                    
                    // get the count number send by the main script
                    var count = evt.getData();

                    for(var i=0; i&lt;count; i++){
                      $.log('iteration ' + i, $.env().getName());
                    }

                    $.env().send('thread.countResponse', i);
                  }
                });
              });

              var dtl = $.new(_.DedicatedThreadListener);

              // In a thread context, the contextual environment is an instance of the DedicatedThread utility class
              $.on($.env(), 'thread.countRequest', dtl);

          });