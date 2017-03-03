# Welcome to the Luau FAQ!
___
## What is Luau?
Luau is a simple PHP powered URL shortener; with AJAX and JSON dependencies.

## How do I setup Luau?
Simply download the latest release from GitHub and then extract it on your web-server.   
*Once extracted open post.php and edit the first line.  
⋅⋅⋅`$url = 'https://lyasin.me';`  
Replace it with the URL for the directory in which you've saved your copy of Luau.
*Ensure you have one json entry in files.json before you run the script.   
...The entry *must* be in the format: `[{"abc":"http:\/\/test.com"}]`


## Is there a demo I can see?
A live demo of Luau is available at https://lyasin.me  
This demo will often be running a development build of Luau, and as such may contain errors. The official release will not.

## What libraries does Luau require?
Luau currently makes use of the following libraries:
- notify.js
- clipboard.js
- Font Awesome
- jQuery.  
All of the above are predefined in *index.php* using cdn's