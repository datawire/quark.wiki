Rosetta stone for Ruby
======================


Example
-------

### Quark

```c++
package MyPackage 1.0.0;

namespace my_namespace {
  interface MyInterface {
    String hello();
  }

  class MyClass extends MySuperClass, MyInterface {
    String my_field;

    MyClass(String value) {
      self.my_field = value;
    }
  }
}
```

### Ruby

```ruby
module Quark  # TODO: should be called MyPackage
  module MyNamespace
    # interface MyInterfaced is erased

    class MyClass < MySuperClass
      attr_accessor :my_field

      def initialize(value)
        @my_field = value
      end
    end
  end

  # Case-preserving alias
  def self.my_namespace
    MyNamespace
  end
end
```

Package
-------

Each `.q` file is a Quark package.
It's name and version is declared as:

```c++
package MyPackage 1.0.0;
```

Quark package maps to a Ruby gem with a top-level module called `Quark`.
(In future this module will be called same as the package, that is `MyPackage`).

```ruby
require "MyPackage"

p Quark # => Quark
```

Interface
---------

Quark interfaces are erased before compiling to Ruby.

Class
-----

Quark classes are mapped straightforwardly to Ruby classes

```c++
class MyClass extends MySuperClass, MyInterface {
  String my_field;

  MyClass(String value) {
    self.my_field = value;
  }
}
```

```ruby
class MyClass < MySuperClass
  attr_accessor :my_field

  def initialize(value)
    @my_field = value
  end
end
```

Aliases
-------

Ruby requires classes, methods, and constants to be capitalized,
while Quark does not.
If Quark name is capitalized, it is preserved.
If Quark name is not-capitalized, like `my_namespace`,
then it is converted to a capitalized name, like `MyNamespace`
plus, there is an alias method generated that preserves the original case.


```c++
namespace my_namespace {
  // ...
}
```

```ruby
module MyNamespace
  # ...
end

def self.my_namespace
  MyNamespace
end
```


Import
------

```c++
import my_package;
```

```ruby
require "my_package"
```

Data types
----------

| Quark               | Ruby                 | 
|---------------------|----------------------| 
| Boolean             | TrueClass/FalseClass | 
| byte/short/int/long | Integer              | 
| float               | Float                |
| String              | String               |
| List                | Array (subclass)     |
| Map                 | Hash                 |

Quark `null` value is mapped to Ruby `nil`.