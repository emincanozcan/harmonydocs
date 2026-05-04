# What should I do if the Image or ImageSpan component would not load an image when a string-type path is passed?

Currently, only constants are supported, so you need to extract the string and wrap it with **$r()**. The code snippet is as follows:

localImageName = $r( 'app.media.icon' )
