*You are here:* [[Home]] > [[Creating your own JSON]] > Creating your own theme JSON

***

# The Basics

Each theme JSON is a dictionary that contains two keys:

- A `json_version` key.
- A `data` key which contains the information for our theme.

Here's an example of a simplistic theme JSON:
```
{
  "json_version": 0.3,
  "data": {
    "name": "My Theme",
    "author": "Your Name Here",
    "css": "https://mywebsite.com/theme.css",
    "type": "modern"
  }
}
```
The theme data displayed in the above example is basic and all you really need. If you were to save this as a .JSON file and skip to "Using your JSON with the customiser" then it should work right now, but there is a lot still to cover if you want user-editable options, mods, or anything of the sort. If you want those, read on!

> For more info on the `json_version`, please reference [["Creating your own JSON"|Creating your own JSON]].

## Theme options in detail

Technically speaking, you can initialise a theme with no keys listed at all. They will all fallback to default values or "Untitled"/"Unknown" values. This is not recommended of course, but if you're just starting then it can help to start slow and be sure everything is working before adding more keys.

Here is a full list of theme keys and their accepted values.

### List of theme keys

| Key | Value | Required |
| --- | --- | --- |
| "name" | string. | recommended |
| "author" | string. | recommended |
| "author_url" | url string. | no |
| "type" | "modern" or "classic". | recommended |
| "css" | string. Either a URL or direct CSS. | no |
| "supports" | array of strings. | no |
| "help" | url string. | no |
| "sponsor" | url string. | no |
| "columns" | dictionary of recommended list columns. See [adding recommended list columns](#adding-recommended-list-columns). | no |
| "cover" | boolean. | no |
| "background" | boolean. | no |
| "style" | array of integers. | no |
| "category" | array of integers. | no |
| "preview" | mixed dictionary. | no |
| "options" | dictionary of option dictionaries. See [adding theme options](#adding-theme-options). | no |
| "mods" | dictionary of mod dictionaries. See [adding modifications](#adding-modifications-mods). | no |
| "flags" | array of strings. | no |

### The type key

The `type` key determines which list type your CSS applies to: modern CSS, or classic CSS. If your theme is made for classic lists, you must specify this key. This value *does* default to modern due to it's popularity, however it is still worth specifying.
```
"type": "classic"
```

### The css key

The `css` key can accept either a direct URL or the CSS code itself. If using a direct URL, you will have to host the CSS somewhere first. If inputting the code itself, you will need to format it so that the JSON will not break. This means keeping everything on one line and escaping various characters. There is a tool in developer mode that will do this for you.

> See [[hosting tips|Hosting tips.]] for help hosting files.

While this key is optional, it will be something you want almost all the time. After all, this is a custom theme and you surely have some custom CSS you want to apply. The use-case for leaving it blank would be if you wish to allocate all functionality to options and/or mods.
```
"css": "https://valeriolyndon.github.io/MAL-Public-List-Designs/Clarity%20Theme/Theme%20-%20Compressed.css"
```

### The supports key

The `supports` key defines what your theme supports. Accepted values are "animelist" and "mangalist". This value defaults to supporting both, but if you only support one or the other it is worth specifying to avoid confusion from users.
```
"supports": ["animelist", "mangalist"]
```

### The help & sponsor keys

The `help` key should contain a URL for users to visit and get help. GitHub, a forum thread, maybe even your profile, whatever you like. It will display at the top of the page with a "?" icon.

The `sponsor` key should contain a URL for users to visit and support you, be that monetarily or emotionally. Patreon, Ko-Fi, your social profile, etc. It will display at the top of the page with a heart icon.

### The cover & background keys

Tell the Customiser whether your theme supports the default MyAnimeList uploader (`true`), or does not (`false`). This informs which Customiser features will be enabled and what install instructions will be displayed to the user.

If your theme uses `url()` CSS for those features, then set these to false!
```
"cover": false,
"background": false
```

### The style key

Different MyAnimeList style pages have differences in their CSS. If your theme only works with one or more of these styles, list their ID numbers inside of an array. Their ID numbers are the number in their page URLs. This key informs which Customiser preview page will be displayed and what install instructions will be displayed to the user.

Default behaviour assumes your theme supports all styles.
```
"style": [1, 2, 3, 4, 5]
```

### The category key

If your theme displays best when starting on a specific category page, use this key to specify by giving it one or more category ID numbers as integers. Users can change this setting in their [list preferences](https://myanimelist.net/editprofile.php?go=listpreferences) under "Default Status Selected". This key informs which Customiser preview page will be displayed and what install instructions will be displayed to the user.
```
"category": [7]
```

Categories use the same numbers as the lists themselves. To find the category number, see the `status=#` text in the URL when you visit a category on your list page.

### The flags key

Theme flags allow you to signal some extra information to the Customiser. Currently, the only flags allowed are `"beta"` or `"alpha"`, to signal release states to users.
```
"flags": ["beta"]
```

## Adding Recommended List Columns

Some themes work great with all list columns. Many others don't, and that's alright! To let users know what columns you recommend being enabled, you can add a "columns" set to your theme.
```
"columns": {
    "mode": "whitelist",
    "animelist": {},
    "mangalist": {}
}
```

The columns section comprises a dictionary with three keys: `mode`, `animelist`, and `mangalist`.

The `animelist` and `mangalist` keys each comprise a dictionary of theme columns and their value. Columns must be typed out exactly as they appear on the MyAnimeList [list settings](https://myanimelist.net/editprofile.php?go=listpreferences) page. Valid values for the column keys are `true`, `false`, or `null`. True means an enabled column, false means a disabled column, and null means optional.

The `mode` is optional and allows the choice between "whitelist", "blacklist", and "greylist" functionality. Whitelist (default) means any columns you don't list are set to `false`. Blacklist mode is the opposite, making non-listed columns `true`. Greylist mode sets all unlisted columns to `null` (indeterminate).

You are allowed to only specify the animelist or only the mangalist, you don't need both. However you must specify at least one.

Here's an example of a working column section:
```
"columns": {
    "mode": "greylist",
    "animelist": {
        "Image": true,
        "Score": true,
        "Progress": true
    }
}
```

## Preview Settings

For those that are picky about how their theme is displayed and wish for the best first impression, there exists the `preview` theme key. This key can contain any mixture of `cover`, `background`, `style`, `category`, or `columns` keys. Treat these exactly as you would the theme keys of the same name. 

When you use any of these keys inside the `preview` dictionary, it will override the base behaviour of that key inside of the preview window without changing the installation options. This is useful when you have ideal `columns` that are different from the list that your theme supports, or when your theme supports a cover image but looks best without one. This key is of course totally optional, so if you are too confused, skip it for now.
```
"cover": false,
"background": false,
"style": [1],
"category": 7,
"columns": {
	"mode": "greylist",
	"animelist": {
		"Notes": false
	},
	"mangalist": {
		"Notes": false
	}
},
"preview": {
	"category": 2,
	"columns": {
		"mode": "blacklist",
		"animelist": {
			"Studios": null,
			"Aired Dates": null,
			"Rating": null,
			"Licensors": false,
			"Storage": false,
			"Genre": false,
			"Demographics": false
		},
		"mangalist": {
			"Magazine": null,
			"Published Dates": null,
			"Retail Manga": false,
			"Genres": false,
			"Demographics": false
		}
	}
}
```

# Adding Theme Options

The `options` section contains a set of option dictionaries. You may have as many options as you want, but each option key must be unique from other options. I recommend only using alphanumeric characters to avoid potential issues and you **must not re-use IDs**.
```
"options": {
    "myOption": {
        "name": "My Option",,
        "description": "This is an option.",
        "type": "text",
        "replacements": [["replacethis", "{{{insert}}}"]],
        "default": ""
    },
    "myOption2": {
        ...
    }
}
```

### List of option keys

| Key | Value | Required |
| --- | --- | --- |
| "name" | string. | recommended |
| "description" | string. | no |
| "type" | string. | yes |
| "replacements" | array of arrays. | depends on type |
| "selections" | url string. | depends on type |
| "default" | various, depending on `type` key. | no |

Each option **must** have a `type`. The `name` and `description` are recommended, but optional, while the other keys will vary depending on the `type`.

## Type

The type controls how the option functions and also what input options it provides the user. There are various valid `type` values, and what other keys you will need and how those keys operate.

### List of types
| Type | description |
| --- | --- |
| text | Provides a basic text field. |
| textarea | Provides an expandable, multi-line text field. |
| color | Provides a color selector. |
| range | Provides a range selector. |
| toggle | Provides a simple on/off switch, similar to mods. |
| select | Provides a dropdown menu with preset choices. |

### Text & textarea types

The `text` and `textarea` types both display text fields. `text` is one line, while `textarea` provides an expandable box. Otherwise, they act the same.

These types both also allow 'qualifiers'. These can be specified within the `type` key by adding a slash and then the qualifier. For example: `text/image_url` or `textarea/content`.

Qualifiers provide extra features to both the user and you, the theme developer, that are useful for specific use-cases. This includes special formatting for the replacements, warnings to the user about their errors, and more.

### List of text/textarea qualifiers
| Qualifier | Description |
| --- | --- |
| content | Formats the output to be a valid value for css "content" properties. This includes adding surrounding double quotes, escaping special characters, and more. |
| image_url | Formats the output to a url() format and warns the user about url errors. Final result includes the surrounding `url()` text. | 
| size | Expects a valid CSS size value. |
| value | Indicates that a generic css value is expected. |
| url_fragment | Formats the output to be URL-safe. This allows niche use-cases such as custom tag names to be specified and easily used in CSS. |

There's also the mythical 'sub-qualifiers'. Only the `value` qualifier allows these, and I promise that's as crazy as we get though. These are indiciated in the same way as qualifiers, with another slash: `text/value/background-position`.

The `value` qualifier accepts any CSS property as a sub-qualifier (must be typed exactly) and adds a link to the Mozilla docs page for that specific CSS property value. Examples:
```
text/value/background-size
text/value/opacity
text/value/object-fit
```

### Color type

The color type is a powerful feature that allows the use of a fully-fledged color picker. This type will output an RGB value. If you want more control of the output, you can make use of some qualifiers and sub-qualifiers.

To start with, use the "insert" qualifier. This qualifier will strip the surrounding parentheses from color outputs. So your output will be `255,255,255` instead of `rgb(255,255,255).
```
"type": "color/insert"
```

Then you may also use sub-qualifiers to define the output color type or strip the alpha value. `hsl`, `rgb`, and `hex` sub-quals define the format to return, while `strip_alpha` prevents any transparency values from entering the output. These sub-qualifiers can be combined via an `&` symbol.
```
"type": "color/insert/hsl&strip_alpha"
```

> I recognise this is ugly, thus the qualifier/sub-qualifier format is slated for change in the future when I have a solid plan. [Input on the implementation is welcomed.](https://github.com/ValerioLyndon/Theme-Customiser/issues/new/choose)

### Range type

The `range` type is a powerful tool for any number you want to keep within set values. Positions, transparency, blur, and more. You can suffix the values inside replacements, ex. % or px.". Ranges also allow several more option keys to be set: `min`, `max`, and `step`. These three keys all accept either a float or integer value. While technically optional as they will default to valid values, it is recommended to set all three to avoid unwanted behaviour.

`min` defines the minimum allowed value. Must be lower than `max`.

`max` defines the maximum allowed value. Must be higher than `min`.

`step` defines the minimum increment between each value in the range. If set to `0.5`, you would get values such as 1.0, 1.5, 2.0, etc. If set to 0.4 with a minimum of 0.2, you would get 0.2, 0.6, 1.0, 1.4, etc.

## Description

The `description` may contain any text you want. You should know that it will display a "read mode" button after a few lines, and that description fields can contain some light BBCode. See the [**BBCode**](#bbcode) section for more info.

## Replacements & Selections

The `replacements` key is an important tool to understand, as it connects user input from the options to your CSS. What replacements do is find a string, then replace it with a new one as defined by the `type` and user input.

The first thing to know is replacements have different formats depending on your option type. Specifically, replacements are different for "toggle" and "select" options. See their sections below for more info. For now we will cover the most common formats which are `text`, `textarea`, and `color` types. In this case, replacements are a simple array of replacement pair arrays. The first item of a pair will be the string the customiser searches for, and the second item will be used to replace the found string. Here's a visualisation of both a single replacement and multi replacement:
```
"replacements": [["this text will be found", "this text will replace it"]]
OR
"replacements": [
    ["replace me!", "i have been replaced."],
    ["also replace me!", "i have also been replaced."]
]
```
> It is important to note that replacements will always replace **all** instances of the string they find. [Have feedback?](https://github.com/ValerioLyndon/Theme-Customiser/issues/new/choose)

To utilise the input from user-facing text fields, you may place any number of `{{{insert}}}` texts in the replacement string. As an example, let's replace the background-size with our users' input:
```
"type": "text/value/background-size",
"replacements": [["background-size: cover", "background-size: {{{insert}}}"]]
```
Or to replace an image:
```
"type": "text/image_url",
"replacements": [["background-image: url(URLHERE)", "background-image: {{{insert}}}"]]
```

### Toggle type

The `toggle` type affects how your `replacements` should be formatted. When your option is a toggle, your replacement pairs should become a set of three.

Instead of the regular `[toFind, willReplace]` format, these are formatted as such:  `[toFind, willReplaceWhenOff, willReplaceWhenOn]`. The third value is another string that will replace the found string, but one will replace the string when the toggle is set to off and the other will replace when the toggle is on. 

> The reason it works this way is to allow toggles to appear correctly toggled "on" or "off" by default by use of default values, while still functioning as intended.

Example:
```
"type": "toggle",
"replacements": [["--toggleTopRatingGold: visible;", "--toggleTopRatingGold: hidden;", "--toggleTopRatingGold: visible;"]],
"default": false
```
Will output: `--toggleTopRatingGold: hidden;`

> Please note that `toggle` type options do not have any user input and therefore will ignore `{{{insert}}}` texts.

### Select type / selections

The `select` type affects other keys quite drastically. This is due to its differing purpose. You can almost think of it as multiple toggle options wrapped into one.

The most obvious change is the base `replacements` key should be removed entirely. Each individual selection will have it's own set of replacements and therefore the option itself does not need any. Speaking of selections, you will need a `selections` key.

The `selections` key is required for `select` type options and contains another dictionary of dictionaries. Each selection dictionary will contain a `label` key and `replacements` key. Here's an example:
```
"type": "select",
"selections": {
    "light": {
        "label": "Light",
        "replacements": [["html {}", "html { prefer-color-scheme: light; }"]]
    },
    "dark": {
        "label": "Dark",
	"replacements": [["html {}", "html { prefer-color-scheme: dark; }"]]
    }
}
```
Each option has it's own ID (seen above as `light` and `dark`). These IDs function much the same as option or mod IDs, keep them unique and alphanumeric.

The `label` simply gives a name to the option so that users know what they are choosing.

The `replacements` function much the same as any other replacements with a string to find and a string to replace the found text.

> Please note that `select` type options do not have any additional user input and therefore will ignore `{{{insert}}}` texts.

### Replacement Notes & Tricks

Replacements will generally be strings, but you may also use regular expressions if you need a bit more power. To use a regular expression, begin the find string with `RegExp/` (case-sensitive, must be this exact string as shown). You are also able to use capture groups as you would normally in RegEx pairs with $1, $2, etc in the replacement string.

> I recommend avoiding regular expressions unless you really need them as they can easily slow things down, but they are a must-have tool for certain use-cases.

Here's an example of how to use them. In this example, we capture the colour value of a property and add in a new border-color property with the same value while leaving the color value untouched.
```
replacements: [["RegExp/color: (.*?);", "color: $1; border-color: $1;"]]
```

> Please note that since these are still JSON strings, you will have to double-escape a lot of the Regex characters. For instance `\s` will become `\\s`.

Replacements only apply to the mod/option they are a child of. So even if you select the entire code with a regex `.*`, it will only change the mod code and your theme code will remain untouched.

Here are some useful regex's if you aren't acquainted with them:
- To add something to the end, use this regex: `["RegExp/$", "I am placed at the end!"]`
- To add something to the start, use this regex: `["RegExp/^", "I am placed at the start!"]`
- To replace everything, use this regex:  `["RegExp/^[\\s\\S\\n]*$", "I am the only text that exists now."]`

## Default values

Adding a `default` key will autofill a value into the field on page load. This value gives the user a basis to work off of and will be considered the base state of the item. If the current state of the option matches the default value, **no replacements will take place**. Generally, the default value is simply to indicate a basic state to the user and will often match what is already in the base CSS.

Default values work in this way (not applying until modified) as to prevent cluttering up the settings object and as to prevent any major changes from happening before the user has interacted with the item. 

> [Have feedback?](https://github.com/ValerioLyndon/Theme-Customiser/issues/new/choose)

Toggle options accept either `true` or `false` values for default.

Select options can have a selection ID as a default value.

# Adding Modifications (Mods)

The `mods` section contains a set of mod dictionaries. Each mod ID must be unique from other mods and is recommended to use alphanumeric characters. **Do not re-use IDs**.
```
"mods": {
    "cat-header": {
        "name": "Category-coloured Header Text",
        "description": "Colours the header to match the referenced categories.",
        "css": {"bottom": "https://valeriolyndon.github.io/MAL-Public-List-Designs/Clarity%20Theme/Mod%20-%20Category-Coloured%20Header%20Text%20Compressed.css"},
        "tags": ["per-category options"]
    },
    "myMod": {
        ...
    }
}
```

### List of mod keys.

| Key | Value | Required |
| --- | --- | --- |
| name | string. | recommended |
| description | string. | optional |
| css | dictionary of additional CSS. | optional. Do not use with "url" |
| url | url string. | optional. Do not use with "css" |
| requires | array of mod ID strings. | optional |
| conflicts | array of mod ID strings. | optional |
| options | dictionary of option dictionaries. | optional |
| tags | array of strings, or dictionary of arrays of strings. | optional |
| flags | array of strings. | optional |

Let's dive into these keys in more depth, beginning with...

## Mod CSS

The `css` key contains a dictionary with three possible keys. You may use one, two, or all three of these keys at once, but there may only be one of each. [Have feedback?](https://github.com/ValerioLyndon/Theme-Customiser/issues/new/choose)
- The `bottom` key places your code below everything else.
- The `top` key places your code above everything else.
- And the `import` key places your code above all regular code, but below all other @\import statements.

> When using the `import` key, you must still add the appropriate import formatting in your CSS. This key only places the code in a certain location.

The value for all these keys will be a string. This string can either be a URL that links to a CSS file, or plain CSS. If using plain CSS, you must appropriately format it for use in JSON with escape characters and keeping it on a single line.

Here's an example of a functioning CSS key:
```
"css": {
    "bottom": "http://example.com/mymod.css"
}
```
And here's an example of a more detailed key with both an import and some regular code.
```
"css": {
    "import": "@\import \"http://example.com/mymod.css\";",
    "bottom": ".selector { property: value; }"
}
```

## Mod Options

Mod options follow the exact same format as theme options. See [Adding Theme Options](#adding-theme-options) for help. Mod options can share IDs with theme options or mods, but they must still be different from option IDs across the same mod.

Here's an example mod with options if you need the visual:
```
"mods": {
    "width": {
        "name": "Change Width",
        "css": {"bottom": "/* Change Width */\n\n.selector { width: 2px; }"},
        "options": {
            "width": {
                "name": "Width",
                "type": "text/size",
                "replacements": [["2px", "{{{insert}}}"]],
                "default": "2px"
            }
        }
    }
}
```

### Mod option flags

The `flags` key for options is only able to be used on mod options. It is an array of strings that allow you to define behavioural tweaks. Currently the only string allowed is `"global"`.
```
"mod": {
	…
	"options": {
		…
		"flags": ["global"]
	}
}
```
The `global` flag makes all replacements on the option affect the **entire** theme CSS. Regularly, replacements only search inside of the mod CSS without affecting the base CSS or other mods. This flag will change this behaviour to affect *everything*. Be careful with this setting as it can easily lead to unintentional results.

## Requirements and Conflicts

The `requires` and `conflicts` keys are two sides of the same coin. They both contain arrays of mod IDs. You must use the ID and **not** the name of the mod, or else it will not work. Mods listed in the `conflicts` array will not be allowed to **en**abled at the same time, while mods listed in the `requires` array will be forced on and not allowed to be **dis**abled.

Here's a code example:
```
"requires": ["exampleVariables", "exampleEnabler"],
"conflicts": ["exampleConflict"]
```

> The `conflicts` option should be set for **both** mods, or else it will only be applied one way.

## URL Mods, i.e Guided Mods

The `url` key accepts a string containing a URL. This allows adding a link to another website or resource that will be displayed in place of a CSS toggle. Using this, you can add links to install guides or other resources. Here's it in use:
```
"url": "https://example.com/myguide.html"
```

URL keys should be used **in place of** the `css` key, not at the same time. The purpose of this key is to allow designers to reference adding mods that are too complicated for a simple on/off switch or require external resources such as browser extensions. You can also link helpful guides.

> This will take the place of the regular on/off toggle for CSS, meaning any `css` key on the same mod as a `url` value will be ignored.

## Mod Tags

The `tags` key at it's most simple is an array of strings. These strings should be descriptive keywords that can assist users to find the mods that most interest them. These tags will be displayed on the customiser GUI for the user to browse through.

If you only have a few mods or don't think users need this functionality, feel free to skip using this entirely.

For more detailed functionality, see the duplicate `Tags` key in the [Collection JSON](https://github.com/ValerioLyndon/Theme-Customiser/wiki/Creating-your-own-collection-JSON#tags).

# Using your JSON with the customiser

To use your JSON with the customiser, you will first need to host your JSON file on a website. Use a file host such as Dropbox, Github, or your own website and then grab the direct URL to your JSON. Place this direct link into a "t" URL parameter on the `/theme` page and visit it to see your JSON in action. Here's an example URL:
```
https://valeriolyndon.github.io/Theme-Customiser/theme?t=https://valeriolyndon.github.io/Theme-Customiser/assets/theme.json
```

***

# Notes

## BBCode

For fields that support it, the BBCode format is the same as [MyAnimeList's](https://myanimelist.net/info.php?go=bbcode), however the theme customiser only supports a select few: bold `[b][/b]`, italic `[i][/i]`, underline `[u][/u]`, strikethrough `[s][/s]`, links `[url=][/url]`, and lists `[list][*]item[/list]`. New-lines should be styled simply as `\n`.

Currently, only various `description` fields support BBCode.