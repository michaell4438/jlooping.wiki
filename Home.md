Welcome to the jlooping wiki!

# Installing

See the *Installing* page on the sidebar

# Usage

The basic format is based off of one simple component: **_scripts_**

## Defining scripts

Scripts can be defined by extending the `ScriptTemplate` class. The script template class has two main methods: `init` and `run`. Both return void, yet only run is required. The `init` function will only be run if the `needsInit` variable of the class is set to `true`. Note that, when finished, the `init` function should set `needsInit` to `false`. Both functions accept the have the parameter `parameters`, of type `ScriptParameters`, more below.

## Running Scripts

All scripts can be added to a `ScriptRunner` object using `addScript`. While you can have two scripts of duplicate types, their `name`s cannot be the same. To run them, you can either use `runOneScript()`, `runConstantly()`, or `runConstantly(long timeout)`.

**More coming soon**

