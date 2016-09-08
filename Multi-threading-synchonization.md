As seen in the console the previous example threads run in parrallel, that is great multiple operations can be executed at the same time without perturbating the main script.

A most common situation in a multi-htreaded environment comes when threads have to work on the same object. As memory is not shared between web workers, this is simply impossible to shared the same reference of an object between different threads.

However, OODK provides a based class to synchronize an object between multiple threads by using the SynchronizedObject utility class.

A SynchronizedObject keep it states synchronized among all threads with which it is synchronized. As it is, all threads store the exact copy of the object.

Moreover a synchronized object can perform a concurrent method invocation on the same method and handles simultaneous calls. This ensures that the method is executed by only one thread at a T time.

The following example shows a basic implementation of the concurrent design pattern: two threads perform the counting on a synchronized object at the same time and store the result in a member property.

As the result is used to perform the counting, the method must be synchronized between threads to avoid calculating the wrong result.

          // ClassA, perform the couting and store the result
          OODK('project', function($, _){

              $.public().extends(OODK.foundation.util.concurrent.SynchronizedObject).class(function ClassA($, µ, _){

                $.private('result', 0);

                $.public(function __initialize(){

                  $.super.__initialize();
                  
                  // define result as a synchronized with the setter setResult
                  µ.defineSynchronizedProperty('result', 'setResult');
                });

                $.private(function setResult(result){
                  µ.setSynchronizedProperty('result', result); 
                });

                $.public(function getResult(){
                  return _.result;  
                });
                
                $.public(function count(){
                  // call a synchronized method invocation
                  // doCount will be called once the lock is gained
                  return µ.setSynchronizedMethodInvocation('doCount', arguments);  
                });

                // perform the counting
                $.private(function doCount(){

                  $.log('start counting, current result is ' + _.result, $.env().getName());

                  var counter = _.result;

                  for(var i=0; i&lt;10000000; i++){
                    counter++;
                  }

                  $.log('end counting', $.env().getName());

                  // update the result
                  _.setResult(counter);

                  if($.envtype() == 'webworker'){

                    // notify the main thread that the couting is erformed using the queue channel.
                    // A 'synchronizedQueue.countResponse' event is automatically triggered
                    // in the main script  with the queue as target
                    this.notify('synchronizedQueue.countResponse', counter);
                  }
              
                });
              });

          });

          // main script, synchronized the object between all threads 
          // and display the result once all couting are done
          OODK(function($, _){

            // import the Thread utility class
            $.import('{oodk}/foundation/utility/Thread');

            // define dependency for ClassA
            $.dependency('{workspace}/project/ClassA', '{oodk}/foundation/utility/concurrent/SynchronizedObject');

            // and import it
            $.import('{workspace}/project/ClassA');

            $.implements(OODK.foundation.EventListener).class(function ThreadListener($, µ, _){

                // number of counting performed
                $.private('counterDone', 0);

                $.private(function __processEvent(evt){

                  var thread = evt.getTarget();

                  if(evt.getType() === 'thread.ready'){

                    // thread is ready, synchronize the object with the current htread
                    a.synchronize(thread);

                    $.on(a, 'synchronizedQueue.countResponse', this);

                  }if(evt.getType() === 'synchronizedQueue.countResponse'){

                    _.counterDone ++;

                    // when all couting are done
                    if(_.counterDone >= a.getThreads().length){

                      // display the result
                      $.log('result of a is ' + a.getResult(), 'main');
                    }

                  }
                });
            });

            //instantiate the synchronized object
            var a = $.new(OODK.project.ClassA);

            var tl = $.new(_.ThreadListener);

            var t1 = $.new(OODK.foundation.util.Thread, 'myThread.js');

            $.on(t1, 'thread.ready', tl);

            var t2 = $.new(OODK.foundation.util.Thread, 'myThread.js');

            $.on(t2, 'thread.ready', tl);

            // activate all threads
            OODK.foundation.util.Thread.self.startAll();
            
           });

           // implementation of the thread, located in myThread.js
           OODK(function($, _){

              $.dependency('{workspace}/project/ClassA', '{oodk}/foundation/utility/concurrent/SynchronizedObject');

              $.import('{workspace}/project/ClassA');

              OODK.foundation.util.concurrent.SynchronizedObject.self.start();

              $.implements(OODK.foundation.EventListener).class(function DedicatedThreadListener($, µ, _){

                $.protected(function __processEvent(evt){

                  if(evt.getType() == 'synchronizedObject.ready'){
                    
                    //start counting when an object is synchronized

                    var synchronizedObject = evt.getTarget();

                    if($.instanceOf(synchronizedObject, OODK.project.ClassA)){
                        synchronizedObject.count();
                    }

                  }
                });
              });

              var dtl = $.new(_.DedicatedThreadListener);

              // listen on the global event synchronizedObject.ready, triggered when an object is synchronized
              // with the current thread
              $.on('synchronizedObject.ready', dtl);

          });