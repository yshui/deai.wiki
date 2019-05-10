## How to run **deai**

```sh
/path/to/deai module.method arguments...
```

Since **deai** is a scripting system, it really doesn't make much sense for **deai** itself to handle the command switches, since all configurable aspects of **deai** can be tweaked from within the scripts. The command line arguments you pass to **deai** really is just an entry point, telling **deai** where to start the execution.

`module.method` here specify a method to call after **deai** has finished loading all pre-defined modules. Usually, you would want to call `lua.load_script`, since that is the method for loading an user-defined lua script.

`arguments...` are the arguments you want to pass to the method call. But they have to be prefixed by a _type tag_, because otherwise **deai** will have no way to figure out how to interpret those arguments (e.g. "1" on the command line could be either a string or an integer). As an example, for `lua.load_script`, the argument will look like `s:/path/to/script.lua`. A complete list of type tags can be found below.

| Type tag |  Type   | Example |
|---------:|:-------:|:-------:|
|    s:    |  string | `s:A_string`|
|    i:    | integer | `i:1` |
|    f:    | float   | `f:1.0` |
