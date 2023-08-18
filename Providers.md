Various Providers/ChangeNotifiers used throughout the application.
# SettingsNotifier (Application Settings)
Various user settings for the application. They are saved in the database.
## Creating New Settings
The different settings are implemented using the enum `ApplicationSetting` in `lib\admin\consts.dart`. To create a new setting, all you have to do is add a new entry to `ApplicationSetting`.
## Settings During Runtime
During application startup, settings are read from the database and stored into the Map `currentSettings` in a `SettingsNotifier` Provider. Load settings from the database using `SettingsNotifier.initialize()`. The settings data in `currentSettings` is used instead of the data in the database. When a value is changed in `currentSettings` the change is asynchronously saved back into the database.
## Get Settings
Settings from the `SettingsNotifier` can be accessed using `SettingsNotifier.currentSettings[applicationSetting]`, where `applicationSetting` is the entry of `ApplicationSettings` that you want to access.
## Changing Settings
Setting values in the `SettingsNotifier` can be changed using `SettingsNotifier.changeSettings(newSettings)`, where `newSettings` is a Map of changes to be made. Each entry in `newSettings` is written in the form of `{APPLICATION_SETTING: NEW_VALUE}`. Changes to the settings will be saved back into the database.
## Listening to Settings
Make widgets listen to settings to make them rebuild when settings are changed. To rebuild a widget when any setting is changed, use `context.read<SettingsNotifier>()` or `Provider.of<SettingsNotifier>(context, listen:true)` inside a builder or build funciton. To rebuild a widget when a specific setting is changed, use `context.select<SettingsNotifier, T>((settingsNotifier) => settingsNotifier.currentSetttings[ApplicationSetting.someSetting]` instead, where `T` is the datatype for `settingsNotifier.currentSettings[ApplicationSetting.someSetting]`.
# ProcessStateNotifier
A ChangeNotifier used to keep track of the ongoing tasks and processes in the application (e.g. saving, loading, exporting, http requests) to prevent errors from user intervention. The app should ignore user input when the system is loading from the database and provide warnings when user tries to exit the app when there are unsaved changes. The ProcessStateNotifier class is defined in `lib\admin\process_state_notifier.dart`. _Currently not fully implemented._
# ThemeManager
A ChangeNotifier in `lib\settings\theme_manager.dart`. Used to handle application's ThemeMode. `ApplicationSetting.darkmodeOn` hold information about which theme mode is in use while `ThemeManager` holds the `ThemeMode` objects themselves. _ThemeManager and the ThemeData objects in main.dart can be assimilated into SettingsNotifier or consts.dart_