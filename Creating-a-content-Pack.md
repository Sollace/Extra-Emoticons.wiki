Firstly you should add the necessary header tags to your script:  

    // @require     https://github.com/Sollace/Extra-Emoticons/raw/master/Core.user.js
    // @include     http://www.fimfiction.net/*
    // @include     https://www.fimfiction.net/*

The @require is used to specify code that is needed for this script to be run (in this case Extra Emoticons Core). The @include tags simply says that this script runs on fimfiction.net.

You will then be able to access methods from the api though the **ExtraEmotes** variable.
The api will then make available some methods you can use to specify the contents for your Emoticon Pack.

The basic one you are most likely to want to use is **ExtraEmotes.addEmoticon**.  

It takes four parameters:  
* **tag:** a short-hand for the emoticons set  
* **search_term:** a name to be used as a trigger term by the search. When that term is used it will include every emoticon from that panel  
* **name:** a name to be shown on the button  
* **emotes:** an array of urls to the images you want to use for emoticons.  

There is also an optional fifth parameter:
* **normalize:** (true/false) used to specify whether or not emoticons from that pack should be displayed the same size as FimFictions default (27x27px). By default it is set to true. Note that even when this is set to false emoticons may still be restricted to a maximum size when displayed in comments.  

Example:  

    var emotes = [
        "http:\\url\to\image\1|optional_name_for_emote",
        "http:\\url\to\image\2",
        ... etc
    ];
    ExtraEmotes.addEmoticons("eg", "Example", "An Example", emotes);




To make a set of non-image emoticons like the Kaomoji Pack you can use **ExtraEmotes.addRaw**. It works similarly to **ExtraEmotes.addEmoticons** except that you give it an array of plain text instead.  

Example:  

    var raws = [
        "text|optional_description_for_emote",
        "text",
        ... etc
    ];
    ExtraEmotes.addRaw("eg", "Example", "An Example", raws);

Also since there are no images with these types of emoticons it will use a default image for the button or you can specify your own by adding its url as a fifth parameter like so.  

    ExtraEmotes.addRaw("eg", "Example", "An Example", raws, "http:\\www ...\super_cool_image.png);

The api also includes a logging mechanism. To access it simply get the logger object through **ExtraEmotes.getLogger**. By default the logger is **stopped** so make sure to call **logger.Start** before trying to use it.

The logger has the following methods:
* **Start(level)** - starts logging with the optional specified minimum level for messages to be displayed.
* **Stop()** - stops logging
* **Pause()** - pauses logging
* **Continue()** - continues logging after being paused
* **Log(message)** - logs a generic/informative message (level of 0)
* **Error(message)** - logs an error message (level 1)
* **Severe(message)** - logs a severe error (level 2) (will always display)
* **SeverException(message, e)** - logs a severe error with an exception (level 2) (will always display)