This service uses Google's Dagger for compile time dependency injection. The basic pattern is that the controllers have their dependencies injected via member variables

e.g.

```
Injector.getInjector(metrics).inject(this);
```

The managers get their dependencies via their constructors.