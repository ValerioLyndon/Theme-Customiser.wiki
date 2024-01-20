*You are here:* [[Home]] > [[Creating your own JSON]] > Creating your own collection JSON

***

# The Basics

A collection JSON allows you to create sets of themes that users can browse through on the main page. These collections link to theme JSONs which will do the actual customisation of themes.

Each collection JSON is a dictionary that contains two keys:

- A `json_version` key.
- A `themes` key which contains an array of basic information for each theme and a URL to their theme JSON.

Here's an example of a simplistic collection JSON:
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
The theme data displayed in the above example is basic and all you really need. If you were to save this as a .JSON file and skip to "Using your JSON with the customiser" then it should work right now.

> For more info on the `json_version`, please reference [["Creating your own JSON"|Creating your own JSON]].

# Collection options in detail

The `themes` key is an array of dictionaries. Each dictionary contains a set of information about the theme. Here is a full list of keys:

| Key | Value | Required |
| --- | --- | --- |
| name | string | recommended |
| author | string | no |
| type | "modern" or "classic" | no |
| url | url string, linking to the theme JSON | yes |
| image | url string | no |
| date | string, formatted as YYYY-MM-DD | no |
| date_added | string, formatted as YYYY-MM-DD | no |
| tags | array of strings, or dictionary of arrays of strings. | no |
| supports | array of strings. | no |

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

## Dates

There are two date options, both are strings formatted as `YYYY-MM-DD` and are used for additional sort options. If even one theme in the collection has a date, the date sort will be enabled for users to use.

The `date` key should contain the release date of the theme. 
```
"date": "2022-08-14"
```

The `date_added` key should contain the date the theme was added to the customiser. 
```
"date_added": "2024-01-14"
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

## "Supports"

The `supports` key defines what your theme supports. Accepted values are "animelist" and "mangalist". This value defaults to supporting both, but if you only support one or the other it is worth specifying to avoid confusion from users.
```
"supports": ["animelist", "mangalist"]
```

# Using the JSON

Once you've completed your JSON, you can use it with the customiser. First, you will need to host your JSON file on a website: either your own, or a file host such as Dropbox. Once you've hosted it, grab the direct URL to your JSON. Place this direct link into a `c` URL parameter on the main customiser page. Here's an example:
```
https://valeriolyndon.github.io/Theme-Customiser/?c=https://valeriolyndon.github.io/Theme-Customiser/assets/collection.json
```