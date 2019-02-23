# Intro to SR-CMD

## Command Syntax

All the commands and arguments are seperated by spaces or `COMMAND [arg1] [arg2] ... [argN]`

For example: `VAR x 0`

## Data types

There are two data types, number and non-number or int, str as in python

All commands are non-number but arguments can be both str or int depending on the chars of the argument

Arguments containing only [0..9] is considered a integer, others ([aA..zZ,$]) are considered as a string

For a string with only [0..9], Add a $ sign before it

## Parsers

The default parser is an interactive REPL, but you can write commands to a file and save it with the extension of *.SHL. To run this, enter `PARSE filename` on the REPL or enter `./src/something.py filename` in a **sh terminal

## String interpolation

Any string argument can be subparsed using a `% `block or `%block%`

There are two types of interpolations

### Static interpolation

This is used to put the value of a variable to a string. To do this, enter the variable name between percents. eg `%var%`. Make sure the variable name does not contain an `@` symbol

### Dynamic interpolation (or parsers)

Parsers are micro-commands inside a percent block which can be passed a argument

All parsers must have a fixed syntax described here: `%@PARSERNAME:ID;ARGUMENT%`.
A parser must start with a `@` and followed by the parser name, this is followed by a colon (`:`) and the id, which can be any string or int, instances of parsers with the same ID will reduce processing time by replacing every id with the result of the parser, instead of one-by-one. Then that is followed by a semicolon (`;`) and the argument, which can only be non-number/string due to nothing! The percent literal is replaced with the result of the parser

eg: `PRINT Your_name_is_%INPUT:0;What_is_your_name?%` 

FYI: underscore (`_`) in args will be converted to spaces!

## Footnote

###### Remember that this is just the intro, we will be learning in-depth in the next pages!
