# Localization

## Overview

The [SmartLocalization](https://www.assetstore.unity3d.com/en/#!/content/7543) asset plugin has been integrated into the Neptune project.

## Design

Any UI asset that is added to the project moving forward should use the SmartLocalization plugin by adding the "Localized Text" component. This component allows you to input the String Key that is to be used during localization.

## Programming

Any code that is written regarding UI strings moving forward should use the SmartLocalization plugin by referencing localized strings as follows:
```C#
SmartLocalization.LanguageManager.Instance.GetTextValue("STRING_KEY_HERE");
```

## Maintenance

Adding new languages is a breeze with the SmartLocalization plugin.

* Open the SmartLocalization window by selecting Window -> Smart Localization

[[images/Localization1.PNG]]

* Find the language you want to add and click "Create"

[[images/Localization2.PNG]]

* Notice the language has been added on the bottom pane. Click "Translate".

[[images/Localization3.PNG]]

* This will open a new window with all of the strings from the root language.

[[images/Localization4.PNG]]

* Go down the list and add the string values for each key in that language (or click "Copy Root" if it's the same as the root language version)

[[images/Localization5.PNG]]

* Click "Save/Rebuild"

And you're done! Neptune checks the available languages on startup and populates the Languages menu dynamically, so there's nothing left to do!

[[images/Localization6.PNG]]
