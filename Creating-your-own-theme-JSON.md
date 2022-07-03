# Project WIP

This information is not complete yet! What information IS here should be correct, but there will be holes until I fill them. Thanks for your patience.

Additionally, all information and functionality listed here is subject to major changes. **There WILL be formatting changes** in the JSON. If you wish to use the customiser while it is still in beta, I recommend [[Creating your own instance of the customiser.|Creating-your-own-instance-of-the-customiser.]] This will prevent your JSON from breaking every time this project is updated. Once this project is out of beta, the formatting should no longer have any major changes.

***

***

***

# Preface

To use your own list designs with the customiser, you will need a JSON file that tells the customiser how to put everything together. This page will help you to create one. If you don't know what JSON is, it's a data format similar to JavaScript objects. But you don't have to know JavaScript for this, don't worry. If you have trouble with JSON formatting, take a closer look at the examples in this post and/or look up online how to format it.

# Getting Started

The JSON file contains a list of themes and all their options. Here's a minimalist functioning example:
```
{
  "mytheme": {
    "name": "My Theme",
    "css": "https://mywebsite.com/theme.css",
    "type": "modern"
  }
}
```
This declares a theme with the ID "mytheme" and the `name` "My Theme". The name is used for display, while the ID is used in various parts of the code. The ID should be a lowercase, alphanumeric set of characters. Ideally, you shouldn't ever change the ID or else users trying to re-use settings may encounter issues. We also have `css` with a URL which contains our theme code, and the `type` of list the CSS will apply to.

If you were to save this as a .JSON file and skip to "Using your JSON with the customiser" then it should work right now, but there is a lot still to cover if you want user-editable options, mods, or anything of the sort. If you want those, read on!

## More theme options

First off, you should know you can add as many themes as you want in this JSON. Simply add a comma and add another theme. Make sure they don't share the same ID.
```
{
  "myTheme": {
    ...
  },
  "mySecondTheme": {
    ...
  }
}
```

Themes also can have quite a few more options, we only showed the necessary ones earlier. 

### List of theme options
```
"name"     // REQUIRED. any name text.
"author"   // optional. author name. displayed in footer.
"image"    // optional. a URL to an image which displays on the browse page.
"css"      // REQUIRED. a URL to the theme code, or the code itself (I would really recommend just linking to the code though).
"type"     // REQUIRED. the list type this theme applies to. either "modern" or "classic". currently unused.
"supports" // optional. an array of lists this theme supports. valid values "animelist" and "mangalist".
"help"     // optional. a URL for users to visit and get help. GitHub, a forum thread, or whatever.
"columns"  // optional. recommended list columns. covered in more detail later.
"options"  // optional. simple theme options/changes. covered in more detail later.
"mods"     // optional. optional additional code. covered in more detail later.
```

## Adding Recommended List Columns

Some themes work great with all list columns. Many others don't, and that's alright! To let users know what columns you recommend being enabled, you can add a "columns" set to your theme.
```
{
    "myTheme": {
        ...
        "columns": {
            "mode": "whitelist", // optional
            "animelist": {}, // required
            "mangalist": {} // required
        }
    }
}
```

The columns section comprises a dictionary with three keys: `mode`, `animelist`, and `mangalist`. The `animelist` and `mangalist` keys each comprise a dictionary of theme columns and their value. Columns must be typed out exactly as they appear on the MyAnimeList [list settings](https://myanimelist.net/editprofile.php?go=listpreferences) page.

Valid values for the column keys are `true`, `false`, or `null`. True means an enabled column, false means a disabled column, and null means optional or indeterminate.

The `mode` is optional and allows the choice between "whitelist", "blacklist", and "greylist" functionality. Whitelist (default) means any columns you don't list are set to `false`. Blacklist mode is the opposite, making non-listed columns `true`. Greylist mode sets all unlisted columns to `null` (indeterminate).

Here's an example of a filled-out column section:
```
"columns": {
    "mode": "greylist",
    "animelist": {
        "Image": true,
        "Score": true,
        "Progress": true
    },
    "mangalist": {
        "Image": true,
        "Score": true,
        "Chapters": true
    }
}
```

# Adding Theme Options

todo

The `options` section contains a set of option dictionaries. Each option key must be unique from other options. **Do not re-use IDs**.
```
{
    "myTheme": {
        ...
        "options": {
            "myOption": {
                "name": "My Option", // required,
                "description": "This is an option." // optional
                "type": "text", // required
                "replacements": [["replacethis", "{{{insert}}}"]] // required* (see option types for more info),
                "default": "" // optional
            },
            "myOption2": {
                ...
            }
        }
    }
}
```

Options have similar options to other entries such as `name` and `description` fields. More importantly, they have `type` and `replacements` keys that control how the option functions.

> `Description` fields can contain some light BBCode. See the [**BBCode**](#bbcode) section for more info.

## Type

There are various valid `type` values, and each will change how the option works and what other keys you will need or even how they operate. Most importantly, this will provide the user with the correct tool to modify the option.

### List of types
```
text     // provides a basic text field.
textarea // provides an expandable, multi-line text field.
color    // provides a color selector. currently, this is in the form of a text field.
toggle   // provides a simply on/off switch. 
select   // provides a dropdown menu with preset choices.
```
`Text` and `textarea` types also allow subtypes, or 'qualifiers'. These can be specified by adding a slash and then the subtype. For example: `text/image_url` or `textarea/content`.

Subtypes provide extra features to both the user and you, the theme developer, that are useful for specific use-cases. This includes special formatting for the code to prevent issues, warnings to the user about their errors, and more.

### List of subtypes
```
content // formats the output to be a valid value for css "content" properties.
image_url // formats the output to a url() format and warns the user about url errors.
size // expects a valid CSS size. warns the user about potential errors.
value // indicates that a css value is expected. 
```
There's also the mythical subsubtypes, or 'subqualifiers'. I promise that's as crazy as we get though. These are indiciated in the same way as subtypes, with another slash: `text/value/background-position`.

Presently, only the `value` subtype allows a subqualifier. This subqualifier accepts any CSS property (must be typed exactly) and adds a link to the Mozilla docs page for a specific CSS property value.

## Replacements

The `replacements` key is an important tool to understand, as it connects user input from the options to your CSS. What replacements do is find a string, then replace it with a new one as defined by the options.

The first thing to know is replacements have different formats depending on your option type. Specifically, replacements are different for "toggle" and "select" options. See their sections for more info. For now we will cover the most common formats which are `text`, `textarea`, and `color` types. In this case, replacements are a simple array of replacement pairs (array of arrays). The first item of a pair will be the string the customiser searches for, and the second item will be used to replace the found string. Here's a visualisation of both a single replacement and multi replacement:
```
replacements: [["this text will be found", "this text will replace it"]]
OR
replacements: [
    ["replace me!", "i have been replaced."],
    ["also replace me!", "i have also been replaced."]
]
```
> It is important to note that replacements are always global. As in, they replace **all** instances of the string they find. [Have feedback?](https://github.com/ValerioLyndon/Theme-Customiser/issues/new/choose)

You want to use the input from the text fields the user is entering, right? This can be done by placing any number of `{{{insert}}}` texts in the replacement string. As an example, let's replace the background-size with our users' input:
```
replacements: [["background-size: cover", "background-size: {{{insert}}}"]]
```

And on a final note, replacements will generally be strings, but you may also use regular expressions if you need a bit more power. To use a regular expression, begin the find string with `RegExp/` (case-sensitive, must be this exact string as shown). You are also able to use capture groups as you would normally in RegEx pairs with $1, $2, etc in the second string. Try to avoid regular expressions unless you really need them as they can easily slow things down. With that said, here's an example of how to use them. Here, we capture the colour value of a property and add in a new border-color property with the same value.
```
replacements: [["RegExp/color: (.*?);", "color: $1; border-color: $1;"]]
```
> Please note that since these are still JSON strings, you will have to double-escape a lot of the Regex characters. For instance `\s` will become `\\s`.

### Replacement Notes & Tricks

Replacements only apply to the mod/option they are a child of. So even if you select the entire code with a regex `.*`, it will only change the mod code and your theme code will remain untouched.

Here are some useful regex's if you aren't acquainted with them:
- To add something to the end, use this regex: `["RegExp/$", "I am placed at the end!"]`
- To add something to the start, use this regex: `["RegExp/^", "I am placed at the start!"]`
- To replace everything, use this regex:  `["RegExp/^[\\s\\S\\n]*$", "I am the only text that exists now."]`

## "Toggle" Options



Options work a little 

## "Select" Options

```
"myOption": {
                "name": "My Option", // required,
                "description": "This is an option." // optional
                "type": "text", // required
                "replacements": [["replacethis", "{{{insert}}}"]] // required* (see option types for more info),
                "selections":
                    "opt1": {
                        "label": "Option 1"
                "default": "" // optional
            },
```


# Adding Modifications (Mods)

The `mods` section contains a set of mod dictionaries. Each mod key must be unique from other mods. **Do not re-use IDs**.
```
{
    "myTheme": {
        ...
        "mods": {
            "myMod": {
                "name": "",        // REQUIRED
                "description": "", // optional
                "css": {},         // optional. Use instead of "url"
                "requires": [],    // optional
                "conflicts": [],   // optional
                "url": "",         // optional. Use instead of "css"
                "options": {},     // optional
                "tags": []         // optional
            },
            "myMod2": {
                ...
            }
        }
    }
}
```
As a quick summary of all these keys:
- `name` and `description` provide user-facing info.
- `css` adds new code to the final CSS output.
- `requires` lists mods that are required for this mod to function.
- `conflicts` lists mods that cannot work with this mod.
- `url` provides a user-facing link to be clicked on and visited.
- `options` provides various user-changable mod options.
- `tags` is a list of relevant keywords.

Let's dive into these keys in more depth.

## CSS

Adding CSS is an important part of modding, of course. The `css` key contains a dictionary with three possible keys.
- The `bottom` key places your code below everything else.
- The `top` key places your code above everything else.
- And the `import` key places your code above all regular code, but below all other @\import statements.

Most of the time, you will probably be using the `bottom` key. 

The value for all these keys is either a URL that links to a CSS file, or plain CSS.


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

Mod options follow the exact same format as theme options. See [Adding Theme Options](#adding-theme-options) for help.

## Requirements and Conflicts

The `requires` and `conflicts` keys are two sides of the same coin. They both contain arrays of mod IDs. You must use the ID and **not** the name of the mod, or else it will not work.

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

The purpose of this key is to allow designers to reference adding mods that are too complicated for a simple on/off switch or require external resources such as browser extensions. You can also link helpful guides.

> This will take the place of the regular on/off toggle for CSS, meaning any `css` key on the same mod as a `url` value will be ignored.

> This **does not** add any CSS to the theme output and should not be confused with the `css` key. [Have feedback?](https://github.com/ValerioLyndon/Theme-Customiser/issues/new/choose)

## Mod Tags

The `tags` key is a simple array of strings. These strings should be descriptive keywords that can assist users to find the mods that most interest them. These tags will be displayed on the customiser GUI for the user to browse through.

If you only have a few mods or don't think users need this functionality, feel free to skip using this entirely.

# Using your JSON with the customiser

You've completed your JSON? Great, then it's time to use it with the customiser. First, you will need to host your JSON file on a website, either your own or a file host such as Dropbox. Once you've hosted it, grab the direct URL to your JSON. Place this direct link into a "data" URL parameter and then you're good to go. This will link to a browse/overview page of all the themes in your JSON. Here's an example:
```
https://valeriolyndon.github.io/Theme-Customiser/?data=https://mywebsite.com/data.json
```
If you want the direct link to a theme you may copy the URL from the browse page. Or, to get it manually, you can link to the `/theme` page with both a `q` parameter and the same `data` parameter as earlier. Example:
```
https://valeriolyndon.github.io/Theme-Customiser/theme?data=https://mywebsite.com/data.json&q=mytheme
```

***

todo



***

# Notes

## BBCode

For fields that support it, the BBCode format is the same as [MyAnimeList's](https://myanimelist.net/info.php?go=bbcode), however the theme customiser only supports a select few: bold `[b][/b]`, italic `[i][/i]`, underline `[u][/u]`, strikethrough `[s][/s]`, links `[url=][/url]`, and lists `[list][*]item[/list]`. New-lines should be styled simply as `\n`.

Currently, only various `description` fields support BBCode.

## References & Help

If you need any further references or help with JSON I would refer you to:
* [The Example JSON (GitHub)](https://github.com/ValerioLyndon/Theme-Customiser/blob/main/assets/data.json)
* [My Own Theme JSON (GitHub)](https://valeriolyndon.github.io/MAL-Public-List-Designs/customiser.json)
* [JSON Reference (Mozilla Docs)](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON)
* [Learn JSON in 10 Minutes (Web Dev Simplified, YouTube)](https://youtu.be/iiADhChRriM?t=109)