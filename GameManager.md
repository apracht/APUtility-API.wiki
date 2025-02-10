# GameManager
_Inherits from Manager_

## Description
A global game manager that persists between scenes and handles application actions and menu navigation.

## Variables

* **public string startingScene** -- The name of the scene that is loaded upon pressing Start Game.
* **public GameObject mainMenu** -- The main, or start, menu.
* **public GameObject loadingScreen** -- The loading screen.
* **public TMP_Text loadingText** -- The text on the loading screen (for animation purposes).
* **public float loadingTextSpeed** -- Controls the speed of the loading text animation.

* **private GameObject activePanel** -- Whichever panel is currently active on the screen -- used for navigation.
* **private TMP_Dropdown activeDropdown** -- Whichever dropdown menu is currently being selected from.
* **private bool isFullScreen** -- Whether or not the game should be running at fullscreen.

## Functions

* **private void Start** -- Sets the active panel to the main menu. (Basically an index 0 for menuing).
* **public void StartGame** -- Starts a new game.
* **public void OpenPanel(GameObject panel)** -- Opens a panel while closing the active panel.
* **public void CloseActivePanel()** -- Closes the active panel.
* **public void OpenAdditivePanel(GameObject panel)** -- Opens a panel without closing the active panel (used for sub-menu navigation).
* **IEnumerator LoadScene(string sceneName)** -- Loads the scene while playing the loading screen animation.
* **public void QuitGame()** -- Quits the game/application.
* **public void SelectFromDropdownMenu(TMP_Dropdown dropdown)** -- Selects a dropdown menu to choose from.
* **public void SetResolution()** -- Sets resolution of the game.
* **public void SetGraphicsQuality()** -- Sets graphics quality.