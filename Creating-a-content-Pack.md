Format for emoticon content packs:

`// @require     http://userscripts.org/scripts/source/181425.user.js`
`// @include     http*://www.fimfiction.net/*`

`var a = [`
    `"http:\\url\to\image\1|optional_name_for_emote",`
    `"http:\\url\to\image\2",`
    `...ect`
`];`
`addEmoticons("short-hand for group", "key term for search", "group name", a, "optional|must panel resize emoticons - true/false");`


As of version 3.5 you can add plain text emoticon sets:
`// @require     http://userscripts.org/scripts/source/181425.user.js`
`// @include     http*://www.fimfiction.net/*`

`var a = [`
    `"text|optional_description_for_emote",`
    `"text",`
    `...ect`
`];`
`addRaw("short-hand for group", "key term for search", "group name", a);`

or if you want a custom image on the group button:
`addRaw("short-hand for group", "key term for search", "group name", a, "http:\\url\to\image\for\button);`