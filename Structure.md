# Application structure

The application is structured in the way that made most sense to this group based on the implemented functionality:

* **Project root**
    * **activities**: contains all general activities.
    * **adapters**: defines custom made adapters.
    * **exceptions**: contains dedicated classes for managing exceptions.
    * **fragments**: contains all fragments that is connected to the navigation bar.
    * **models**: defines database entities.
    * **tasks**: contains tasks used in the project, like asynchronous downloading of Google-profile images.
    * **utils**: contains utilities like: observer, database, cache, settingshandler, divetable and globals.

**General** values, drawables, layout is stored under the default resource package. We've added some extra folder inside this that includes:
* a menu folder containing a custom menu for the cog-wheel preference button.
* a xml folder containing the preferences.xml file used in the SettingsFragment

## Class diagram
This diagram displays an overview of all classes used in this project without the relations between them. They are however sorted into their respective packages. Use the zoom in the brower to see the details.

![Class diagram](https://github.com/larsjohan/DiversLogbook/blob/master/images/classdiagram.png)