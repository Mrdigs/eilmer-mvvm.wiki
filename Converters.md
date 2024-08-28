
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

```typescript
type WithID<T> = { id: number; value: T };

class UidConverter<T extends object> implements IConverter<T[], WithID<T>[]> {

  convertFrom(viewModelValue: T[], ctx: BindingContext): WithID<T>[] {
    // Load or inititialize a Map to store the IDs against the values
    // Plus a count which we can increment every time an unknown value is found
    const store = this.getStore(ctx);
    let count = this.getCount(ctx);

    try {
      return viewModelValue.map((eachValue) => {
        if (!store.has(eachValue)) {
          store.set(eachValue, ++count);
        }
        return { id: store.get(eachValue) as number, value: eachValue };
      });
    } finally {
      // Ensure our count and store are saved
      this.setCount(ctx, count);
      this.setStore(ctx, store);
    }
  }

  // If the array is written back to the view model, we just need to
  // unwrap the elements to the original format
  convertTo(viewValue: WithID<T>[], _ctx: BindingContext): T[] {
    return viewValue.map((eachValue) => eachValue.value);
  }

  getCount(ctx: BindingContext): number {
    return ctx.getAttribute("count") || 0;
  }

  setCount(ctx: BindingContext, count: number) {
    ctx.setAttribute("count", count);
  }

  getStore(ctx: BindingContext): Map<T, number> {
    // Note we are using a WeakMap here so that the context can be
    // garbage collected once we are done with the binding
    return ctx.getAttribute("map") || new WeakMap<T, number>();
  }

  setStore(ctx: BindingContext, store: Map<T, number>) {
    ctx.setAttribute("map", store);
  }
}
```

Now we have a generic converter which assigns a unique id to each array element that can be used as a key, and remains consistent across re-renders so the component can remove elements, add elements, or sort the array with no rendering issues, and can be used throughout the application wherever needed:

```typescript
const userViewModel = {
  users: [new User("Alice"), new User("Bob"), new User("Charlie")],
};

const usersConverter = new UidConverter<User>();

function App() {
  // The type of "users" is WithID<User>[], due to the type inference in useBinding
  const [users, setUsers] = useBinding(userViewModel, "users", usersConverter);

  const removeUser = (user: WithID<User>) => {
    return () => {
      setUsers(
        users.filter((userWithId) => {
          return userWithId.id !== user.id;
        })
      );
    };
  };

  return (
    <ul>
      {users.map((userWithId) => (
        <li key={userWithId.id}>
          {userWithId.value.name}{" "}
          <button onClick={removeUser(userWithId)}>x</button>
        </li>
      ))}
    </ul>
  );
}
```

### Built-in Converters

Eilmer ships with a handful of built-in converters for common use cases.

#### DateTimeConverter

A general purpose date/time converter implementation class that converts between a `Date` and a `string` representation of the date using `Intl.DateTimeFormat`.

##### Usage



#### isoDateConverter

#### isoDateTimeConverter

#### numberConverter

A converter instance 

#### notConverter
