# AppInventor Explorer
One of the challenges of AppInventor is sharing code blocks. I may update this wiki with interesting or useful blocks.

## Dealing with JSON
Terrain tiles in Explorer are represented with JSON. I needed a generic way to look up values, so I created the following helper procedures. An example query for the method is:
`tilesets[2].terrains[7].name`
This query would return the name of the 7th terrain in the 2nd tileset. The procedure follows AppInventor's list index convention, starting with 1.

![JsonLookup](https://s3.amazonaws.com/appinventor-explorer-wiki/JsonLookup.png)

![JsonGetIndex](https://s3.amazonaws.com/appinventor-explorer-wiki/JsonGetIndex.png)

![JsonGetItemAtIndex](https://s3.amazonaws.com/appinventor-explorer-wiki/JsonGetItemAtIndex.png)