# typescript-checkpoint# Converting React Components from JavaScript to TypeScript

## Greeting Component

### Changes Made

1. Renamed the file from `Greeting.jsx` to `Greeting.tsx`.
2. Created an interface called `GreetingProps`.
3. Added `name: string` to define the type of the `name` prop.
4. Used `React.FC<GreetingProps>` to type the functional component.
5. TypeScript now validates that the component receives a string as the `name` prop.

### Benefits

* Improves type safety.
* Helps catch errors during development.
* Makes the code easier to understand and maintain.

## Counter Component

### Changes Made

1. Renamed the file from `Counter.jsx` to `Counter.tsx`.
2. Created an interface called `CounterState`.
3. Added `count: number` to define the type of the state property.
4. Used `Component<{}, CounterState>` to specify that the component has no props and uses the `CounterState` interface.
5. Typed the state object with `CounterState`.
6. Added `: void` to the `increment` method because it does not return a value.

### Benefits

* Ensures state values use the correct data types.
* Reduces runtime errors.
* Provides better code completion and error checking in VS Code.

## Conclusion

TypeScript improves React applications by adding static typing, making code more reliable, easier to debug, and easier to maintain.
