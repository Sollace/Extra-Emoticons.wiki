Firstly you should add the necissary header tag to your script:  

    // @require     https://github.com/Sollace/Extra-Emoticons/raw/master/Core.user.js
    // @include     http*://www.fimfiction.net/*

Next you simply have to put the urls of the images you want to use as an emoticons into an array and call 'addEmoticon()'.
    
    var emotes = [
        "http:\\url\to\image\1|optional_name_for_emote",
        "http:\\url\to\image\2",
        ... etc
    ];
    addEmoticons("eg", "Example", "An Example", emotes);

If you wish to add plain text emoticons simply do the same except call 'addRaw()'.  
 
    var raws = [
        "text|optional_description_for_emote",
        "text",
        ... etc
    ];
    addRaw("eg", "Example", "An Example", raws);

PLain text emoticon sets can also have a custom icon defined for their button by simply adding it's url in as another parameter to 'addRaw()'.
or if you want a custom image on the group button:  
    addRaw("eg", "Example", "An Example", raws, "http:\\www ...\super_cool_image.png);