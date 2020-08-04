# A Obojobo NPM module

## index.js
Obojobo module registration.  This is the first step in how obojobo finds code in chunks. It allows this package to register it's code to be included in database migrations, express server code, client javascript files, and format conversions.  Webpack uses this to find scripts to compile.

## adapter.js
Viewer and Editor. Translates both directions between Obojobo JSON and OboModel/Backbone.

## converter.js
Editor only. Translates both directions between Obojobo JSON and Slate JSON.

## editor-registration.js
Editor only. Registers all the chunk parts needed for the editor. 

## viewer.js
viewer version of editor-registration (needs a rename)

## empty-node.json
Editor only. An empty node in slate JSON format.  Used for spawning new instances of this in the editor.
