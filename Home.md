# Welcome to the Timecards wiki!

## Roadmap

When time permits, I'd like to continue improving this application.  Here's a list of features that didn't make it into version 1.0:

* The user should be able to specify the location of the Timecards database.  There should be a field in the Configuration form that lets the user change the path.
* The application currently uses WinForms.  Currently, when this application is run on a high-density display, it will look fuzzy, since Windows 10 will attempt to scale the application to look reasonably close to the intended size.  To fix this, you can change properties in the shortcut so that it is aware of the display density (DPI or dots per inch).  This program needs to be DPI-aware - that is, it needs scale all visual components accordingly so that the font size also changes with this setting.