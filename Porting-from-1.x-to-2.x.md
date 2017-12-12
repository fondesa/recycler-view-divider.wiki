The version 2.x introduces the following breaking changes:
* Removed all the deprecated APIs from 1.x (factories and utils)
* Removed all the XML default properties of a divider
* Changed the usage of the cell's margins to support RTL

### Porting of the factories
All the factories have now a manager relative class:
* `DrawableFactory` → `DrawableManager`
* `MarginFactory` → `InsetManager`
* `SizeFactory` → `SizeManager`
* `TintFactory` → `TintManager`
* `VisibilityFactory` → `VisibilityManager`

### Porting of the default properties
The properties `recycler_view_divider_size`, `recycler_view_divider_margin_size`, `recycler_view_divider_inset_before` and `recycler_view_divider_inset_after` are now removed. The same result can be obtained using a `RecyclerViewDivider.BuilderProvider` as explained [here](https://github.com/Fondesa/RecyclerViewDivider/wiki/Usage#centralized).

