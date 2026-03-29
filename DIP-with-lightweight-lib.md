# Benefits of Using @computerwwwizards/dependency-injection Library

Using a dedicated dependency injection library like @computerwwwizards/dependency-injection (BasicContainer) provides significant advantages over implementing a manual container from scratch.

## my first experience with this library.
I think using this library gave me some advantages since first time of usage. For example: I got it when i wanted to understand about DIP. The main reason of using this lib is the powerful capability of use abstract interfaces. Then all the abstract interfaces takes part from the beginning. And it is clear the usage of plugins. Well it is obvious this library has more than this first approach but I wanted to write something about it.

## Usage code in this example 
In order to mention some advantages in this example. I will show some differences with the last implementation of DIP with a DIP container made from scratch, too basic.

###  1. Factory Functions (Lazy Initialization)
This gets me very interesting because i didnt use it but it is possible to register services in a lazy way. Then you have to add an array with tags as second parameter of the registerPlugin function. Finally you just have to apply and pass the tags you wanted to apply. It is very useful for separating environments plugins like mocks or something.

here we have the code:
```
// Manual Container - Must instantiate immediately
container.register('notifier', new NotificationService());  // Created now

// BasicContainer - Created on-demand
container.bindTo('notifier', (ctx) => ({
    send: (recipient, message) => { ... }
}), 'singleton')  // Created when first requested

container.registerPlugin(notifierPlugin, ['some-tag']);

```

Benefit: Services are instantiated only when needed, reducing startup time and memory usage.

### 2. Lifecycle Management (Scopes)
This part it's very clear i guess. We can define the reason why every service is registered. Maybe we need a different instance every time we get the instance or not. And that is possible with this lib just only passing a value as string to the third param using 2 options _singleton_ or _transient_.

```
// Singleton - Same instance every time
ctx.bindTo('notifier', factory, 'singleton')
container.get('notifier') === container.get('notifier')  // true

// Transient - New instance each time
ctx.bindTo('logger', factory, 'transient')
container.get('logger') === container.get('logger')  // false
```

There is so much to write down but now i will continue exploring more about the lib.

thanks for reading.



