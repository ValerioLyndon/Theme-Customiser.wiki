This information is not complete yet, although there may be some information here as I slowly fill it out. Thanks for your patience.

***

# Preface

To use your own list designs with the customiser, you will need a JSON file that tells the customiser how to put everything together. This page will help you to create one. If you don't know what JSON is, it's a data format similar to JavaScript objects. But you don't have to know JavaScript for this, don't worry. If you have trouble with JSON formatting, take a closer look at the examples in this post and/or look up online how to format it.

# Getting Started

The JSON file, henceforth referred to as the data json or simply "data", contains a list of themes and all their options. A most simple example would look something like this:
```
{
  "mytheme": {
    "name": "My Theme",
    "css": "https://mywebsite.com/theme.css",
    "type": "modern"
  }
}
```
This declares a theme with the ID "mytheme" and the `name` "My Theme". The name is used for display, while the ID is used in various parts of the code. Ideally, you shouldn't ever change the ID or else users trying to re-use settings may encounter issues. We also have `css` with a URL which contains our theme code, and the `type` of list the CSS will apply to.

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

Themes also can have quite a few more options, we only showed the necessary ones earlier. **A full list of theme options are as follows:**
```
"name"    // REQUIRED. any name text.
"author"  // optional. author name. currently unused
"css"     // REQUIRED. a URL to the theme code, or the code itself (I would really recommend just linking to the code though).
"type"    // REQUIRED. the list type this theme applies to. Either "modern" or "classic".
"help"    // optional. a URL for users to visit and get help. GitHub, a forum thread, or whatever
"columns" // optional. recommended list columns. covered in more detail later.
"options" // optional. simple theme options/changes. covered in more detail later.
"mods"    // optional. optional additional code. covered in more detail later.
```


***

# Using your JSON with the customiser

todo

`https://valeriolyndon.github.io/Theme-Customiser/?theme=mytheme&data=https://mywebsite.com/data.json`

***

todo

Description fields can contain some light BBCode. The BBCode format is the same as [MyAnimeList's](https://myanimelist.net/info.php?go=bbcode), however the theme customiser only supports a select few: bold `[b][/b]`, italic `[i][/i]`, underline `[u][/u]`, strikethrough `[s][/s]`, and lists `[list][*]item[/list]`. New-lines should be styled simply as `\n`.

***

# Notes

If you need any further references or help with JSON I would refer you to:
* [My Own Theme JSON]()
* [JSON Reference (Mozilla Docs)](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON)
* [Learn JSON in 10 Minutes (Web Dev Simplified, YouTube)](https://youtu.be/iiADhChRriM?t=109)