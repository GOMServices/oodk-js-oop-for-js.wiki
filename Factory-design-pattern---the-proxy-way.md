The factory design pattern defines an interface for the generation of new instances.

The main advantage is to reduce dependencies between classes by centralizing dependencies around the factory implementation.

The following example use the proxy keyword to implement this pattern.

          $.public().class(function MyFactory(){

            $.static(function($, µ, _){
            
                // factory for class ClassA
                $.proxy(_.ns.ClassA).public('createClassA');

                // factory for class ClassB
                $.proxy(_.ns.ClassB).public('createClassB');
            });
          });