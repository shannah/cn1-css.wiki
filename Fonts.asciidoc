You can use both system fonts and true type fonts in your CSS stylesheet.  True Type fonts need to be defined in a `@font-face` directive before they can be referenced.  True-type fonts have the advantage that you can specify their sizes in generic terms (e.g. `small`, `medium`, `large`) and in more specific units such as millimeters (`mm`).

**Example TTF Fonts**

[source,css]
----
@font-face {
    font-family: "Montserrat";
    src: url(res/Montserrat-Regular.ttf);
}


SideCommand {
    background-image: none;
    border: none;
    color: white;
    font-family:  "Montserrat-Bold";
    font-style: bold;
    padding: 1mm 2mm 1mm 2mm;
    margin: 1mm;
    text-decoration: none;
}
----

The above example uses a TTF font that is located in the `res` directory (relative to the CSS file).  This is used for the "SideCommand" style.