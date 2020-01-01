# Welcome to the Timecards wiki!

## Roadmap

When time permits, I'd like to continue improving this application.  Here's a list of features that didn't make it into version 1.0:

* The user should be able to specify the location of the Timecards database.  There should be a field in the Configuration form that lets the user change the path.
* The application currently uses WinForms.  Currently, when this application is run on a high-density display, it will look fuzzy, since Windows 10 will attempt to scale the application to look reasonably close to the intended size.  To fix this, you can change properties in the shortcut so that it is aware of the display density (DPI or dots per inch).  This program needs to be DPI-aware - that is, it needs scale all visual components accordingly so that the font size also changes with this setting.
* If you're like me and you want to create timecards for past dates - such as when you get back from vacation, and you want to make timecards that reflect your time off - you can do so by making new timecards and then changing the date.  Unfortunately, any activity you create for these historical timecards will be marked as "after midnight".  There ought to be an alternate way to create a batch of timecards that isn't affected by the "after midnight" feature - and would be quicker than creating them one at a time.
* The status bar is an under-used feature.  I should look for additional ways to display information in the status bar.

Looking further down the line, here are some plans for version 2.0:

* The original goal was to make this application run in .NET Core rather than the legacy .NET Framework.  I really wanted this to be a cross-platform product, but I had to abandon that idea early on.
* The UI ought to be replaced with a XAML-based (WPF) set of forms.  XAML forms are vector-based rather than pixel-based, so they automatically scale properly on high-density displays.
* A user table ought to be added to the database and a user ID added to the Timecards table so that a multi-user environment can be supported.
* We've gone through all the trouble of using Entity Framework on SQLite, so it should be fairly easy to add an option to use a SQL Server data store.
