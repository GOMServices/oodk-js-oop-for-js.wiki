The factory design pattern defines an interface for the generation of new instances.

The main advantage is to reduce dependencies between classes by centralizing dependencies around the factory implementation.

The following example describes the standard approach.

          // class located in {workspace}/myProject/MyFactory.js
          OODK('myProject', function($, _){

              $.public().class(function MyFactory(){
                
                $.static(function($, µ, _){
                    
                    // factory for ClassA
                    $.public(function createClassA(num){
                        var instance = $.new(OODK.myProject.ClassA);

                        instance.setValue(num);

                        return instance;
                    });

                    // factory for ClassB
                    $.public(function createClassB(){

                        // define a loose dependency 
                        // ClassB is loaded only if it needs to
                        $.import('{workspace}/myProject/ClassB');

                        return $.new(OODK.myProject.ClassB);
                    });
                });
                
              });
          });

          // class located in {workspace}/myProject/ClassA.js
          OODK('myProject', function($, _){

              $.public().class(function ClassA(){

                $.private('val');

                $.public(function setValue(val){
                    _.val = val;
                });
                
                $.public(function calculateSum(val){
                    // without the MyFactory class we generate
                    // therefore ClassA would be dependent of ClassB
                    // var b = $.new($.ns.ClassB);

                    // thanks to the Factory design pattern
                    // ClassA is only dependant of MyFactory 
                    var b = $.ns.MyFactory.self.createClassB();

                    return b.calculateSum(_.val, val);
                });
              });
          });

          // class located in {workspace}/myProject/ClassB.js
          OODK('myProject', function($, _){

              $.public().class(function ClassB(){
                
                $.public(function calculateSum(v1, v2){                    
                    return (v1 + v2);
                });
              });
          });

          // code located in main.js
          // main is only dependant of MyFactory
          // all together, both ClassA and main are dependant of a unique class MyFactory
          // otherwise main would be dependant of ClassA, ClassA would be dependant of ClassB
          // on this basic example it could appear not really valueable but on large project it can saves time
          // and enhanced the evolutitivity of the software
          OODK(function($, _){

              // define dependencies for Class MyFactory
              // ClassB is loosely dependant of MyFactory as we don't need to specify this dependency
              $.dependency('{workspace}/myProject/MyFactory', '{workspace}/myProject/ClassA');
              
              $.import('{workspace}/myProject/MyFactory');

              var a = OODK.myProject.MyFactory.self.createClassA(1);

              $.log(a.calculateSum(2)); // outputs 3
          });