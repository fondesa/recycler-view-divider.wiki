A basic version of the divider can be attached to a `RecyclerView` through this line:

```java
RecyclerViewDivider.with(context)
               /* Add optional specific properties here. */
               .build()
               .addTo(recyclerView);
```

### Defaults

All dividers in the app have these default values:
* color → #CFCFCF
* size → 1dp

### Properties
The divider can be customized with several properties:
1. **General**
    * asSpace() → optimized method to use the divider as a simple space
    * hideLastDivider() → hide the divider after the last group of items

2. **Common for every item**
    * color(int) → change color
    * drawable(Drawable) → change drawable
    * tint(int) → change drawables' tint
    * size(int) → change height for an horizontal divider, width for a vertical one
    * inset(int, int) → change left/right inset for an horizontal divider, top/bottom for a vertical one

3. **Specific for each item**
    * drawableManager(DrawableManager) → set color/drawable
    * insetManager(InsetManager) → set inset
    * sizeManager(SizeManager) → set size
    * tintManager(TintManager) → set tint
    * visibilityManager(VisibilityManager) → set visibility

### Customization level

There are two levels of customization:
* centralized customization → used to have a **common** configuration for each divider
* specialized customization → used to have a **specific** configuration related to a divider instance.

#### Centralized
In order to specify the same properties for each divider, your `Application` class must implement the interface `RecyclerViewDivider.BuilderProvider`. The method `provideDividerBuilder()` must return a new instance of `RecyclerViewDivider.Builder` that contains the initial configuration of a builder created through `RecyclerViewDivider.with()`:

```java
public class App extends Application implements RecyclerViewDivider.BuilderProvider {
    @NotNull
    @Override
    public RecyclerViewDivider.Builder provideDividerBuilder(@NotNull Context context) {
        return new RecyclerViewDivider.Builder(context)
                .color(Color.RED)
                .size(context.getResources().getDimensionPixelSize(R.dimen.divider_size));
    }
}
```

#### Specific
The specific configuration of a divider must be done with `RecyclerViewDivider.with()`.
This method will return the basic divider with the additional centralized defaults.
This means that every method called on the instance returned by `RecyclerViewDivider.with()` will override the default values if set.