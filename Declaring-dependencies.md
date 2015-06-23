Dependencies allow a mod to include certain files into their source. Currently this is reserved for APIs built into the mod. Later it may be possible for other mods to create libraries, but not now.

Defining a dependency:

* Add this to your modinfo.json before the closing curly brace.

Depends : [ 

]

* Add the dependency you want in between the brackets inside quotations.

Depends : [ 

"block" 

]

* If there is multiple dependencies, add a comma after all entries but the last.

Depends : [ 

"event" 

"block" 

]

Depends : [ 

"event", 

"block" 

]