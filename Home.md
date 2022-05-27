Welcome to the jlooping wiki!

# Installing

See the *Installing* page on the sidebar

# Usage

The basic format is based off of one simple component: **_scripts_**

## Defining scripts

Scripts can be defined by extending the `ScriptTemplate` class. The script template class has two main methods: `init` and `run`. Both return void, yet only run is required. The `init` function will only be run if the `needsInit` variable of the class is set to `true`. Note that, when finished, the `init` function should set `needsInit` to `false`. Both functions accept the have the parameter `parameters`, of type `ScriptParameters`, more below.

## Running Scripts

All scripts can be added to a `ScriptRunner` object using `addScript`. While you can have two scripts of duplicate types, their `name`s cannot be the same. To run them, you can either use `runOneScript()`, `runConstantly()`, or `runConstantly(long timeout)`.

In version 1.1.0, support was added for `setShouldExit(boolean)` in the `ScriptRunner` class which allowed you to set whether or not the script should run the next script or break. Running using a timeout may be deprecated soon.

## Global Script Parameters

These are some global script parameters that are passed to every script when it is called, in the `run` and `init` functions of a script. It is defined as a `ScriptParameters` object. This has a few different methods that you can use in your scripts:

* `void doOneLoop()`: Do all other scripts once, and them resume here
* `Request getRequest(Class<? extends Request> clazz)`: More below
* `Object issueRequest(Object inputParameters, Request request)`: More below
* `void addGlobalVariable(GlobalVariable variable)`: More below
* `GlobalVariable getGlobalVariable(String name)`: More below

### Global Variables

A global variable has two main methods: `getValue` and `setValue`. They do exactly as they are named. There isn't much I can say without including a code snippet

```java
ScriptParameters.GlobalVariable<Integer> var = parameters.getGlobalVariable("counter");
System.out.println(var.getValue());
var.setValue(var.getValue() + 1);
```

Do note that you can use any type in a Global Variable, but you need to make sure that you know the type to avoid casting errors. The constructor takes one parameter: `name`, which is a `String` and no variables with duplicate names can exist.

### Requests:

Requests are ways of sharing functions between different scripts. They return and accept the `Object` type, so you can cast it to **almost** anything, but be careful when using them.

To get a request based on its class, use the `getRequest` function from `ScriptParameters`.
To issue a request, use the `issueRequest` function from `ScriptParameters`.
To add a request, use the `addRequest` function in the `ScriptRunner`.

## The Conditional Script Template

The `ConditionalScriptTemplate` is an extension of `ScriptTemplate`. There are a few changes:
* `init` is the same as the regular `ScriptTemplate`.
* Code is added to the `toRun` function.
* the `toRun` function will only run if `shouldRun` returns 'true`.

## Using classes not based off of ScriptTemplate (Only in 1.2 and above)

The `ConvertToScript` acts like a regular ScriptTemplate, but you can run code from another class. To do so, just call the constructor with the following paramaters:
 * `String name`: The name to appear in the ScriptRunner, same as any normal script's name
 * `Object code`: This is an instance of the class that has the code you want to run
 * `String initFunctionName`: The name of the init function. It should have no paramaters. If there is no init function that you want to add, leave it blank
 * `String loopMethodName`: Same as above, but behaves like a normal ScriptTemplate's `run` function, but cannot be left blank. Also must have no paramaters.