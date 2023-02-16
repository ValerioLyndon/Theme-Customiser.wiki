# Preface

A collection JSON allows you to create sets of themes that users can browse through on the main page. These collections link to theme JSONs which will do the actual customisation of themes.

# Creating the JSON

The format of collections is very similar to a theme JSON, but with multiple entries and less information. The basic layout of any collection is a dictionary that contains:

- A `json_version` key with a float value.
- A `themes` key with an array of dictionaries for each theme.

A collection can contain as many themes as you want.

Here's a visual example:
```
{
    "json_version": 0.3,
    "themes": [
        {
            "name": "My Theme",
            "author": "Your Name Here",
            "type": "modern",
            "url": "https://example.com/theme.json"
        }
    ]
}
```

The "json_version" allows for backwards compatibility with older JSON. If you are creating a new JSON, you should set this to the current version available, which is `0.3` right now. All the information on this page is based on this version.

The `themes` key is an array of dictionaries. Each dictionary contains a set of information about the theme. Here is a full list of keys:

| Key | Value | Required |
| --- | --- | --- |
| name | string | recommended |
| author | string | no |
| type | "modern" or "classic" | no |
| url | url string, linking to the theme JSON | yes |
| image | url string | no |
| date | string, formatted as YYYY-MM-DD | no |
| tags | array of strings, or dictionary of arrays of strings. | no |

And an example of a filled-out theme:
```
{
    "name": "Clarity",
    "author": "Valerio Lyndon",
    "image": "https://i.imgur.com/6nh4NhC.png",
    "type": "modern",
    "url": "https://valeriolyndon.github.io/MAL-Public-List-Designs/Clarity Theme/clarity.json"
}
```

## Name, Author, and Type

These fields all act the same as the identical fields in [[the theme JSON|Creating-your-own-theme-JSON]]. While these fields *can* be set differently from each other, it is recommended to keep them the same to be clear to the user.

## URL

A direct link to a JSON theme file.

> See [[hosting tips|Hosting tips.]] for help hosting files.

## Image

A direct link to an image file. Image will be displayed in a 16:9 format at a resolution of 240x135px. Thus, I don't recommend an image much bigger than that. Even though you are free to do what you want in your own collections, any themes in the default collections will have image sizes enforced.

> [Image hosting help & tips.](https://github.com/ValerioLyndon/MAL-Public-List-Designs/wiki/Image-Hosting-Tips)

## Date

A string containing the release date of the theme, formatted as `YYYY-MM-DD`. This field is used for additional sort options. If even one theme in the collection has a date, the date sort will be enabled for users to use.
```
"date": "2022-08-14"
```

## Tags

The `tags` key at it's most simple is an array of strings. These strings should be descriptive keywords that can assist users to find the themes that most interest them. These tags will be displayed on the browser GUI when you have more than ~5 entries. If you only have a few themes or don't think users need this functionality, feel free to skip using this entirely.

Here's an example of a tag array:
```
"tags": ["my tag", "It can be almost anything you want", "Hi!"]
```

For more advanced use with categorised tags, you can instead use a dictionary. This dictionary is essentially multiple tag arrays like we saw above, but with category labels. Here's an example use:
```
"tags": {
  "layout": ["cover"],
  "source": ["My Hero Academia"],
  "other": ["my tag", "It can be almost anything you want", "Hi!"]
}
```

## Flags

Currently, the only flags allowed are `"beta"` or `"alpha"`, to signal release states to users.
```
"flags": ["beta"]
```

# Using the JSON

Once you've completed your JSON, you can use it with the customiser. First, you will need to host your JSON file on a website: either your own, or a file host such as Dropbox. Once you've hosted it, grab the direct URL to your JSON. Place this direct link into a `c` URL parameter on the main customiser page. Here's an example:
```
https://valeriolyndon.github.io/Theme-Customiser/?c=https://valeriolyndon.github.io/Theme-Customiser/assets/collection.json
```

***

# Notes

## References & Help

If you need any further references or help with the customiser format or JSON I would refer you to:
* [Example Collection JSON (GitHub)](https://valeriolyndon.github.io/Theme-Customiser/json/collection_example.json)
* [My Own Theme JSON (GitHub)](https://valeriolyndon.github.io/MAL-Public-List-Designs/customiser.json)
* [JSON Reference (Mozilla Docs)](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON)
* [Learn JSON in 10 Minutes (Web Dev Simplified, YouTube)](https://youtu.be/iiADhChRriM?t=109)