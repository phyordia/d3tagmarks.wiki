**3dtagmarks** is a visualization of tagged bookmarks. The size of the circles of each tag is proportional to the number of links associated to it, and tags with common links will be connected. This is an example of a [d3.js](www.d3js.org) force-directed graph.

The projects has three files, which you can/need to tweak to properly suit your needs.
`d3tagmarks.js` - The javascript src.
`d3tagmarks.css` - The stylesheet for the visualization.
`bookmarks.txt` - The text file with your bookmarks.

###See an example [here](http://phyordia.com/rneves/data/#main).

#Instalation

Fork the repository into your working server.
In your HTML `<head>` section add the following:

    <div id="viz" class="vizarea"></div>
    <div id="displaylinks" class="displaylinksarea"></div>
    <script src=".../d3tagmarks/d3tagmarks.js" charset="utf-8"></script>

Now you need to do some teaks.

#Tweaks

1 - Make sure your bookmark file is being loaded from the correct directory. In `d3tagmarks.js`, edit the following line with the correct path:

    // get the data
    d3.csv("../../projects/d3tagmarks/bookmarks.txt", function(data) {
    [...]

2 - In the `d3tagmarks.css`, edit at will the appearance of the SVG elements.

3 - Edit your own bookmarks! The `bookmarks.txt` file must have the header line, followed by entries with the following format:

    Bookmark Title,URL,tag1;tag2;...;tagN