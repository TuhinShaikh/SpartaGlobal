# Java Exceptions

## The hierarchy

`Throwable` sits under `Object` and has two main branches: `Error` and `Exception`. `RuntimeException` is under `Exception`.

![Java throwable hierarchy](figures/exception-hierarchy.svg)

`RuntimeException` and its subclasses are unchecked. Other exception subclasses are generally checked. Checked exceptions must be caught or declared; unchecked exceptions do not have that compiler requirement.

## Handling an exception

If a method does not handle an exception, it moves up to the method that called it. If nothing handles it before it reaches the top of the call chain, the program stops with an error.

A stack trace shows where the exception happened and the calls that led there. Exceptions also carry a message and may have a cause.

Catch an exception when the program can do something useful with it. Avoid catching `NullPointerException` everywhere; prevent invalid states where possible.

The lecture briefly mixed up checked and unchecked, then corrected itself. The definitions above are from the later explanation. Its code example mentions invalid time values `-1` and `24`, but the complete method contract was not captured.

*Source: Week 2 Java exceptions class material.*
