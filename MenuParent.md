## Description

Controls a parent menu, allowing for menu navigation and creating menu elements straight from the inspector.

## Variables

* **public GameObject defaultSubMenu** -- The default submenu that the parent menu opens up to.
* **public List<MenuElement> menuElements** -- A list of menu elements that be spawned in via inspector.
* **private GameObject activeSubMenu** -- The submenu that is currently active.

## Functions

* **private void OnEnable()** -- Sets the active submenu to the default submenu.
* **public void OpenMenu()** -- Opens the active submenu.
* **public void OpenSubMenu(GameObject subMenu)** -- Sets the submenu to the active submenu and closes the previous submenu.
* **public void CloseSubMenu()** -- Closes the active submenu.