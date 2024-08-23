
### BindingContext

**Name of this class may change**

Converters are designed to be reusable. That is, a single instance can be used by numerous bindings at the same time, which keeps things lean and clean. It means, though, that the `Converter` methods should **never** store any kind of state as a local instance member. 

But there are many scenarios where storing some kind of state relating to a specific binding is useful or even necessary. This is the purpose of the _bindingContext_ parameter in both the _convertFrom_ and _convertTo_ methods, which is an instance of `BindingContext` and contains two methods for this purpose:-

**`setAttribute(key: any, value: any)`**

Stores an arbitrary value in a `Map` which can later be retrieved from the same `BindingContext`.

**`getAttribute(key: any)`**

Retrieves a previously stored value in the same `BindingContext`.

#### Example Usage

As an example, imagine our view model has some array of values, and in the view we want the user to be able to add or remove elements from this array. In React, when you are creating an array of components, you need to give each component a _key_ property with a unique so that React can accurately keep track of required DOM changes between re-renders. 

But what if the values in the array do not have any kind of unique identifier? Sometimes React developers will use the array index, but this will not work in our case because elements can be removed from the array and so there is no guarantee that a given element will have the same index on every re-render.

This is the kind of scenario that is begging for a Converter to solve, so lets implement one:

