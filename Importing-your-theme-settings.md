If you installed your CSS layout by using the Theme Customiser, you can import your settings back into the tool to make changes or update to the newest version of the CSS quickly and easily. This page will walk you through the process and the pitfalls.

## Finding your settings

To import anything, you need some exported settings. These can be exported directly by using the Export Settings tool while customising, but should also be found at the top of any CSS that was copied from the Customiser. The settings should look something like this:
```
{"data":"https://valeriolyndon.github.io/MAL-Public-List-Designs/Clarified Theme/clarified.json","mods":{"avatar":{"position":"center"},"highlight-favourites":{}},"theme":"Clarified"}
```

To get the settings from your CSS:
1. Go to the [style page](https://myanimelist.net/ownlist/style) in which you installed the theme.
2. Navigate to the "Add Custom CSS" header in the sidebar.
3. Copy your entire code from the Custom CSS box. 

![](https://i.imgur.com/9IsLQDg.png)

> *Tip: There should be a "select all" option in your right-click menu inside of the CSS editor.*

## Importing your settings

Now that you have your settings copied, or CSS containing settings copied, all you have to do is put it into the Customiser.

1. Go to the [Customiser's home page](https://valeriolyndon.github.io/Theme-Customiser/).
2. Find and click the "Import Settings" button. At time of writing, it is located at the top right.

![](https://i.imgur.com/kKIoFcK.png)

3. Paste your settings/CSS into the text field and click "Import Settings".

![](https://i.imgur.com/kVGwQP9.gif)

You should be automatically redirected to your theme's customisation page with all your mods and settings installed. If any mistmatches are detected, you may be prompted on what action you want to take. These dialogues should be self-explanatory when read. If there are any errors during application of your settings, such as a missing mod, you will be notified by a popup in the corner of the page.

## Things to beware!

When you import any settings, it is important to note 3 things:
1. The customiser will fetch the most recent version of the theme CSS any time you visit the page and reinstall. This means that the appearance may change if the author has updated the theme since you last installed.
2. Similarly, the mods and options may get updated and work differently to how you remember or very occasionally may not exist at all anymore (the import process will warn you if a setting does not exist).
3. The customiser cannot detect any changes you manually made to your CSS or any additional CSS you added after the first install. If you added any modifications manually or tweaked values inside the code, these will be lost when you reinstall via the Customiser.

> *Tip: It's always wise to keep a backup of your CSS in a text file while you make any big changes, especially one as big as reinstalling a theme.*