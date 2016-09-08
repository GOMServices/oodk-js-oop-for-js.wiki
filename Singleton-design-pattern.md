The purpose of the singleton design pattern is to reduce the instantation of a class to a unique instance.

It is used mainly as optimization to avoid generating multiple useless instances.

          
          $.import('{oodk}/api/Cloneable');

          // for a complete implementation of the singleon design pattern
          // the class does not implement the Cloneable interface
          $.public().class(function Configurator($, µ, _){

            // delcare the initializer as private
            // to avoid outside instanciatation 
            $.private(function __initialize(){});
            
            $.static(function($, µ, _){

                // store the instance in a static private property
                $.private('instance');
                
                // generate the instance if not yet defined
                // As the new instance is called in the static context of the class
                // access to the initializer is authorized 
                $.public(function getInstance(){
                    
                    if(!$.isset(_.instance)){
                        _.instance = $.new($.ns.Configurator);
                    }

                    return _.instance;
                });
            });
          });

          var config = this.Configurator.self.getInstance();

          var config2 = this.Configurator.self.getInstance();

          $.log(config === config2); // outputs true

          $.new(this.Configurator); // throw an exception as the initializer is declared as private
          // and cannot instantiated outside of its context

          $.clone(config); // throws a OODK.foundation.CloneNotSupportedException as class Configurator 
          // does not implements the Cloenable interface