# VAR

## Usage

`VAR [varname] [value]`

## Docs

Sets the value to the variable in the global variable store]

## Examples

* `VAR test 1`
* `VAR string-var hey!`

# INC

## Usage

`INC [var] [?step]

## Docs

Increments the variable by the step. If no step is provided, defaults to 1

If the variable is not found in the global variable store, goes to PANIC MODE

## Examples

* `INC var`
* `INC var 2`

## Bugs

* Panics when put a negative number in step, that is the reason of the `DEC` command

# DEC

## Usage

`DEC [var] [?step]

## Docs

Decrements the variable by the step. If no step is provided, defaults to 1

If the variable is not found in the global variable store, goes to PANIC MODE

## Examples

* `DEC var`
* `DEC var 5`

## Bugs

* Panics when put a negative number in step, that is the reason of the `INC` command


