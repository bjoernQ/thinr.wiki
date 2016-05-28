# Concepts

Thinr is built around the concept of _tasks_. A _task_ is a sequence of _functions_ which are executed serially.

Functions get parameters passed from Thinr.

A function running on the main tnread gets the target component and a parameter.

A function running in background gets the application context, a parameter and a _flow control_ instance. This can be used to check if the task has been cancelled.

If a task gets cancelled an optional _onCancel function_ is executed on the main thread. It gets the target passed and the last known result as the parameter.

A _task_ is defined via _Thinr.task_. A needs can have as many functions as you want. The _task_ definition ends with _endsOnMain_ or _endsInBackground_ and can optionally have an _onCancel_ function.

The execution of a _task_ depends on the _activation state_ of the _target component_.

A _target component_ can be anything. Thinr doesn't make any assumptions about it. In most cases it will be your activity or your fragment but it can be really anything. It can be useful to use a Java interface as the type of the component which is implemented by the fragment / activity to increase testability and feature separation of concerns but that is totally up to you.

You need to inform Thinr about the activation state of the _component_. Use _onResume_ to signal a transition into active state and _onPause- to signal a transition into the passive state. This way Thinr doesn't force you to inherit from Thinr classes and leaves it up to you what "active" actually means to your component.

_Tasks_ are addressed by a name and the name of the component. If your applicaton can have multiple instances of the same component at the same time it's a good idea to "calculate" the component name instead of having a constant value. (But that is up to you and your needs. In most cases having a constant value works just fine.)

# Functions

When using Java 7 you have to use instances of static nested classes which implement the Thinr functional interfaces.

When using Java 8 you can use real lambda expressions. It it not allowed to reference the outer scope of the lambda from within the lambda body since this will result in leaks. This situation is recognized during the creation of the task and will result in a run time error. In the future it would be nice to have a custom Lint rule to catch these kind of errors during compile time rather than getting the exceptions at run time (which is still way better than having to hunt for memory leaks).