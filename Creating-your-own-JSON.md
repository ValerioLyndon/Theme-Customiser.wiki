# Preface

To use your own list designs with the customiser, you will need a JSON file that tells the customiser how to put everything together. This page will help you know where to start. Before anything else, you should know there exists a [developer mode](https://valeriolyndon.github.io/Theme-Customiser/dev) with built-in validation, preview, and dev tools. I highly recommend making use of this to help everything make sense.

If you don't know what JSON is, it's a data format which is easy for programming languages to parse and understand. If you don't already know JSON, you should still be able to follow these wiki pages, just keep a close eye on the examples provided and for further help see the [linked references](#references--help). 

**You should also know some terms:**
- "string": Text, surrounded by double quotes. E.x: `"My text here"`.
- "integer": A whole number. E.x: `1`, `2`, `-3`.
- "float": A decimal number. E.x: `0.3`, `1.6`.
- "key(s)": A named item, followed by a value. E.x: `"key": "value"`.
- "dictionary": A set of key/value pairs separated by commas, denoted by curly braces `{}`.
- "array": A set of items separated by commas, denoted by square brackets `[]`.
- "boolean": A value of either `true` or `false`.

# The basics of all Customiser JSON.

While there are several types of JSON for use with different parts of the Customiser, each file will have these main features:

- The base level will be a dictionary.
- This dictionary will contain:
- - A `json_version` key with a float value.
- - A key specific to the function of the JSON.

We go into more detail about the second key in the function-specific pages. For now, just know that the `json_version` key allows for backwards and forwards compatibility with different JSON formats. If you are creating a new JSON file, you should set this to the current version available, which is **0.4** right now. All the information on this wiki is based on this version. If you are updating your old JSON, there is a tool in developer mode to assist.

Now you know, feel free to proceed to any of the function-specific tutorial pages:

- [[Creating your own theme JSON]], to create an installable CSS theme.
- [[Creating your own collection JSON]], to create a browse-able directory of themes.

# References & help

For help hosting files:
* [[Hosting Tips (GitHub)|Hosting tips.]]
* [Image hosting help & tips.](https://github.com/ValerioLyndon/MAL-Public-List-Designs/wiki/Image-Hosting-Tips)

For help with JSON:
* [The Example JSON (GitHub)](https://valeriolyndon.github.io/Theme-Customiser/json/theme_example.json)
* [My Own Collection JSON (GitHub)](https://valeriolyndon.github.io/MAL-Public-List-Designs/customiser.json)
* [My Own Theme JSON (GitHub)](https://valeriolyndon.github.io/MAL-Public-List-Designs/Clarity%20Theme/clarity.json)
* [JSON Reference (Mozilla Docs)](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON)
* [Learn JSON in 10 Minutes (Web Dev Simplified, YouTube)](https://youtu.be/iiADhChRriM?t=109)