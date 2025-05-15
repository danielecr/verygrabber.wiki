This is an old snippet to define a grabber by XPath deploying the recursive nature of DOM (Document Object Model) provided by the PHP class [DOMDocument](https://www.php.net/manual/en/class.domdocument.php)

There is an undocumented feature "$do_debug" that is a global variable used to switch to interactive debug in case of error on specific object type "array".

In tests directory there is an old html for testing, and the associated JSON structure to parse it.

This project is dated somewhere around 2016, and the code wasn't updated so far.

The schema.json format is very simple:
1. define a root object with attribute `"type": "array"` to point to the container of a table, a set of divs, or any kind of repeated elements
2. specify `"repeatOn": "//xpath/to/containing/element"` on the root object
3. define in "elementDef" attribute the grabbing&extracting directives, possibly nesting type:array if there are repeated elements inside the repeted element (as you guessed, here is were the recursive nature of DOM is deployed)

While it is an old project, it has some interesting idea, and something that could be done better.

## Improvement

- Interactive definition: list all first level, then second level, and so on, to inspect and interactively define a schema
- Document staff, with more test cases.
- Translate in NodeJS: php is good, but NodeJs natively support DOM
- Translate in Golang: both NodeJs and PHP are good, but compiled staff run faster.
- Use well known Python scraper library ... ops, yes, it exists and adopts a better standard

If interested fork and send PR.