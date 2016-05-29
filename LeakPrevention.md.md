# Leak Prevention

In order to prevent leaks there are some rules for the lambdas (and implementations of the functional interfaces) passed to Thinr.

In your lambda expression you are not allowed to reference any variable or member of the enclosing scope. That means in a function running on the main thread you have to use the given target to reference members. You are not allowed to reference local variables of the enclosing scope. For java 7 that means you need to implement the functional interfaces in static nested classes (or in a top level class). If you don't follow these rules you will get a runtime error.

Some special care is currently needed regarding the initial parameter passed to the task: You can pass whatever you like but you _should not_ directly or indirectly (implicit or explicitly) reference the component any anything else that could cause a leak. It's quite uncommon to do so and currently there is no check preventing you from doing so. _Having such references from the passed task parameter can cause a leak. Don't do it._

Having a check for these situations at runtime will introduce some significant overhead. It won't be added until there is a mechanism to turn those checks off. (e.g. it might be okay to have it checked in dev builds but you don't want to have those checks in release builds)

