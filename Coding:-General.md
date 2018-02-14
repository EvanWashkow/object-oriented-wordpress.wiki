1. Whenever two distinct features intersect, they do so in the smallest way possible.

    1. Scenerio: A Site instance has multiple different attributes such as its title, description, url, and others. One of these items is the currently active theme, and it is here we have a conundrum. There really should be a "Themes" manager where a user can Enable / Disable, Activate / Deactivate different themes across the network and different sites. Following the guideline, we want to create the smallest possible interface between the two, and treat the information similar to a database linking table.

    2. Bad:
        1. `$site->getActiveTheme()`: Retrieves our in-house `Theme` object instance
            1. Tightly coupled to **our** implementation of a theme
            2. Not flexible or extensible
            3. Arrogantly assumes everyone will be using our implementation of Themes (which they may not be)

        2. `$site->setActiveTheme()`: Switches site themes
            1. Violates separation of concerns: a site should only be concerned with retrieving and setting (basic) details about itself, and should not become entangled with issues of theme management.

    3. Good:
        1. `$site->getActiveThemeID()`: Retrieves unique identifier for the currently-active theme
            1. User can use the theme ID _however_ they want to
            2. Easily passed to the Theme manager for additional operations