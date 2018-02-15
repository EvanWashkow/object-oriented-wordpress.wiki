1. Do not use mapped arrays. Use objects instead.

2. Whenever two distinct features intersect, they should use the smallest interface possible.

    1. Scenerio: A Site instance has multiple different attributes such as its title, description, url, and others. One of these items is the currently active theme, and it is here we have a conundrum. There really should be a "Themes" manager where a user can Enable / Disable, Activate / Deactivate different themes across the network and different sites. Following the guideline, we want to create the smallest possible interface between the two, and treat the information similar to a database linking table.

    2. Bad:
        1. `$site->getActiveTheme()`: Retrieves our in-house `Theme` object instance
            1. Tightly coupled to **our** implementation of a theme
            2. Not flexible or extensible
            3. Arrogantly assumes everyone will be using our implementation of Themes

        2. `$site->setActiveTheme()`: Switches site themes
            1. Violates separation of concerns. A site should only be concerned with retrieving and setting (basic) details about itself, and should not become entangled with issues of theme management.

    3. Good:
        1. `$site->getActiveThemeID()`: Retrieves unique identifier for the currently-active theme
            1. User can use the theme ID _however_ they want to
            2. Easily passed to the Theme manager for additional operations


3. Use parallel ABI interfaces

    1. Never use singletons
        1. Singletons are always an excuse from using other, stronger and clearer structures

    2. Top-level managers (ex: `\WordPress\Sites`)

        1. `static class`

        2. `::Get()`
            1. No parameters: returns a list of ALL available values
            2. One parameter: returns that value (if it is set)
            3. Array: retrieves all matching values

        3. `::Add()`
            1. One parameter: adds item and returns object instance for it

        4. `::Delete()`
            1. One parameter: deletes item
            2. Array: deletes multiple items

        5. ~~`::Activate()`~~: reverses `Deactivate()`
            1. Use the appropriate routine in the model

        6. ~~`::Deactivate()`~~: similar to `Delete()` but not permanent
            1. Use the appropriate routine in the model

        7. ~~`::Update()`~~
            1. Use the appropriate routine in the model