# Methods

## SetControlVisibility

Arguments:

* _string_ tag: The property name.
* _bool_ visibility: Whether the property control should be visible or not.

SetControlVisibility can be used to hide or show controls in the entity panel, based on the property name, used as tag.

Example:

```csharp
IEntityPanel panel = GetEntityManager().panel.EntityPanels[typeof(Route)] as IEntityPanel
panel.SetControlVisibility("SegmentMarkingsTimeInterval", true)
```