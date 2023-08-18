# Application Settings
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
Make widgets listen to settings to make them rebuild when settings are changed. To rebuild a widget when any setting is changed, use `context.read<SettingsNotifier>
# RPN Calculation
The risk priority number (RPN) for assets are calculated with the formula `system score * breakdown frequency * breakdown impact`. 