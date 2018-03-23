1. Follow the guidelines from [php-libraries](https://github.com/EvanWashkow/php-libraries/wiki)

2. Do not use mapped arrays. Use objects instead.

3. Whenever two distinct features intersect, do so in the smallest interface possible.

    1. Scenerio: A Site instance has multiple different attributes such as its title, description, url, and others. One of these items is the currently active theme, and it is here we have a conundrum. There really should be a "Themes" manager where a user can Enable / Disable, Activate / Deactivate different themes across the network and different sites. Following the guideline, we want to create the smallest possible interface between the two.

    2. **Ask yourself**: Which feature is being added to the other?
         1. In the above example, themes are added to sites, therefore, sites should never reference themes. Rather, themes should seen as an extension to sites and should perform whatever site actions is necessary to activate / deactivate different themes.


4. Use parallel ABI interfaces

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