# Introduction

## Command Components

The system primarily is there to execute a type of command somewhere in the hierarchy of a CLI tools sub commands.

Lets say we have an app called `demo` that has commands `demo say` and `demo think` the `say` and `think` bits are commands. In this example these are commands of type `exec` - they run a shell command.

If we had a command `demo deploy status` and `demo deploy upgrade` then generally the `deploy` would not perform any action, it's there mainly to achor sub commands and show help information. Here the `deploy` command would be of type `parent`.

Generally I would suggest nested commands are structured as `root -> parent -> parent -> exec` and never `root -> parent -> exec -> exec`. If you do decide to do that I strongly suggest the first exec is a read only action like showing some status. User should feel safe to execute parents without unintended side effects.

## Flags and Arguments

Often we need to pass some parameters to commands, for example if we have one to upgrade some software it might be `demo upgrade 1.2.3`.  Here the `1.2.3` is an argument, you can have a number of arguments and they can be set to be required or optional.  If you have multiple arguments an optional one can not be before a required one.

Flags are generally kept for optional items like `demo upgrade 1.2.3 --channel=nightly`, here we pass a flag `--channel`. At present we only support flags with string values.  We intend to support enums of valid values and boolean flags.

# Reference

## Command Types

As we saw above we have `parent` and `exec` types of commands. Users can add more but these are the core ones we support today.

Most commands are made up of a generic set of options and then have one or more added in addition to specialise them.

### Common properties reference

Most commands include a standard set of fields - those that do not or have special restritions will mention in the docs.

Lets look at how we can produce this command:

```
usage: demo say [<flags>] <message>

Says something using the cowsay command

The command called defaults to cowsay but can be configured using the Cowsay configuration item

Flags:
  --help             Show context-sensitive help (also try --help-long and --help-man).
  --cowfile=FILE     Use a specific cow file

Args:
  <message>  The message to display
```

It's made up of a `commands` member that has these properties:

```yaml
name: example
description: Example application
version: 1.0.0
author: Opertions team <ops@example.net>

commands:
  - 
    # The name in the command: 'example say ....' (required)
    name: say

    # Help showng in output of 'example help say' or 'example say --help` (required)
    description: |
      Says something using the cowsay command

      The command called defaults to cowsay but can be
      configured using the Cowsay configuration item

   # Selects the kind of command, see below (required)
   type: exec # or any other known type

   # Optionally you can run 'example say hello' or 'example s hello' (optional)
   aliases:
     - s 

   # Arguments to accept (optional)
   arguments:
    - name: message
      description: The message to display
      required: true

   # Flags to accept (optional)
   flags:
     - name: cowfile
       description: Use a specific cow file
       placeholder: FILE

   # Sub commands to create below this one (optional, but see specific references)
   commands: []
```

Since version `0.0.4` if a specifc flag or argument has a finite number of options, you can limit it using the `enum` option and we have a `default` option to complement it, here's an example:

```yaml
flags:
  - name: eyes
    description: Control the eyes of the cow
    enum: ["*", "+", "x", "@"]
    default: "+"
```

If any option other than those are supplied an error will be raised. If `--eyes` is not given it will default to `+`.

### `parent` reference

A parent is a placeholder, you can have a command like `example deploy status` and `example deploy upgrade`, here the `deploy` is a `parent`. It's just there to group related commands and takes no action on it's own.

It requires the the `name`, `description`, `type` and `commands` and the optional `aliases`.

It does not accept `flags`, `arguments` or `confirm_prompt`.

```yaml
name: deploy
description: Manage deployment of the system
type: parent

# Commands are required for the parent type and should have more than 1
commands: []
```

### `exec` reference

An exec runs a command, it is identical to the generic example above and accepts flags, arguments and sub commands.  The only difference is that it adds a `command` and `environment` (since `0.0.3`) items.

Below the example that runs cowsay integrated with [configuration](Configuration):

```yaml
name: say
description: Says something using the cowsay command
type: exec

environment:
  - "MESSAGE={{ .Arguments.message}}"

command: |
      {{ default .Config.Cowsay "cowsay" }} "{{ .Arguments.message | escape }}"

arguments:
   - name: message
     description: The message to display
     required: true
```

The `command` is how the shell command is specified and we show some [templating](Templating).  This will read the `.Config` hash for a value `Cowsay` if it does not exist it will default to `"cowsay"`. We also see how we can reference the `.Arguments` to access the value supplied by the user, we escape it for shell safety.

We also show how to set environment variables using `environment`, this too will be templated. This was added in version `0.0.3`.