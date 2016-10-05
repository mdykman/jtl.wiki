## Introduction to JTL 
jtl is designed to be used as a command-line tool, a scripting language and as an HTTP server wither stand-alone server or as a standard WAR.

### Inspiration for JTL
JSON has ascended dramatically over the last few years as a data interchange format taking over the space and function once occupied by firmly by XML.  

While XML can be seen as heavyweight in contrast to JSON, it was a significant improvement over the patchwork of proprietary inventions which had previously been used, so much so that standards bodies such as the W3C adopted it quickly and spearheaded many standards specifications. The DOM API (Document Object Model), XPath, XQuery, XSL and many others were developed and ratified by industry leaders to accommodate a unified approach to tooling, taking advantage of the well-defined, generic nature of XML.

As JSON as risen to overtake this space, we saw the rapid addition of JSON handling capabilities to nearly every major language. In the absence of anything like a DOM API, each language has it's own abstraction for representing JSON data. There is no XPath, no XSL nor anything like it.

### command line
These example will use files which are stored in the repository at `src/test/resources`

We assume that jtl has been installed correctly and is available at the command line.

Use `src/test/resources` as the current directory.

The file `people.json` describes an array of objects 

    [{
       "name": "Jasmine Daugherty",
       "id": "558a0750ed9439f04ce78be3",
       "eyeColor": "green",
       "element": "fire"
    }, {
       "name": "Boyd Atkinson",
       "id": "558a0750dc8657c510cc05e1",
       "eyeColor": "brown",
       "element": "ice"
    }, {
       "name": "Petty Shelton",
       "id": "558a075036f23b391dad96db",
       "eyeColor": "blue",
       "element": "candy"
    }, {
       "name": "Byrd Hebert",
       "id": "558a0750960cdff814f14bb9",
       "eyeColor": "green",
       "element": "fire"
    }, {
       "name": "Parks Berg",
       "id": "558a0750dee279e5ca3ed92c",
       "eyeColor": "green",
       "element": "ice"
    }, {
       "name": "Teri Stevenson",
       "id": "558a0750f34b44ee5754a2bd",
       "eyeColor": "blue",
       "element": "candy"
    }, {
       "name": "Dorothea Munoz",
       "id": "558a0750a941ec9ba32b8ff9",
       "eyeColor": "brown",
       "element": "ice"
    }]

get a count of the number of objects

     $ jtl -e "count()" people.json
    7

enumerate the available keys

     $ jtl -e "keys()" people.json
     [ "name", "id", "eyeColor", "element" ]


obtain an array of names

     $ jtl -e "name" people.json
    [ "Jasmine Daugherty", "Boyd Atkinson", "Petty Shelton", "Byrd Hebert", "Parks Berg", "Teri Stevenson", "Dorothea Munoz" ]

get a collation of specific attributes

      $ jtl -e "{name:name,id:id}" people.json
     {
        "name": [ "Jasmine Daugherty", "Boyd Atkinson", "Petty Shelton", "Byrd Hebert", "Parks Berg", "Teri Stevenson", "Dorothea Munoz" ],
        "id": [ "558a0750ed9439f04ce78be3", "558a0750dc8657c510cc05e1", "558a075036f23b391dad96db", "558a0750960cdff814f14bb9", "558a0750dee279e5ca3ed92c", "558a0750f34b44ee5754a2bd", "558a0750a941ec9ba32b8ff9" ]
     }

get a subset of attributes in separate objects

      $ jtl -e "*/{name:name,id:id}" people.json
    [{
       "name": "Jasmine Daugherty",
       "id": "558a0750ed9439f04ce78be3"
    }, {
       "name": "Boyd Atkinson",
       "id": "558a0750dc8657c510cc05e1"
    }, {
       "name": "Petty Shelton",
       "id": "558a075036f23b391dad96db"
    }, {
       "name": "Byrd Hebert",
       "id": "558a0750960cdff814f14bb9"
    }, {
       "name": "Parks Berg",
       "id": "558a0750dee279e5ca3ed92c"
    }, {
       "name": "Teri Stevenson",
       "id": "558a0750f34b44ee5754a2bd"
    }, {
       "name": "Dorothea Munoz",
       "id": "558a0750a941ec9ba32b8ff9"
    }]

simple grouping

    $ jtl -e "group(element)" people.json
    {
       "fire": [{
          "name": "Jasmine Daugherty",
          "id": "558a0750ed9439f04ce78be3",
          "eyeColor": "green",
          "element": "fire"
       }, {
          "name": "Byrd Hebert",
          "id": "558a0750960cdff814f14bb9",
          "eyeColor": "green",
          "element": "fire"
       }],
       "ice": [{
          "name": "Boyd Atkinson",
          "id": "558a0750dc8657c510cc05e1",
          "eyeColor": "brown",
          "element": "ice"
       }, {
          "name": "Parks Berg",
          "id": "558a0750dee279e5ca3ed92c",
          "eyeColor": "green",
          "element": "ice"
       }, {
          "name": "Dorothea Munoz",
          "id": "558a0750a941ec9ba32b8ff9",
          "eyeColor": "brown",
          "element": "ice"
       }],
       "candy": [{
          "name": "Petty Shelton",
          "id": "558a075036f23b391dad96db",
          "eyeColor": "blue",
          "element": "candy"
       }, {
          "name": "Teri Stevenson",
          "id": "558a0750f34b44ee5754a2bd",
          "eyeColor": "blue",
          "element": "candy"
       }]
    }
    
`map()` applies an expression to every value in an object

    $ jtl -e "group(element)/map(eyeColor)" people.json
     {
        "fire": [ "green", "green" ],
        "ice": [ "brown", "green", "brown" ],
        "candy": [ "blue", "blue" ]
     }

