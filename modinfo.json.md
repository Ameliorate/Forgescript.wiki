A JSON formatted file containing info about the mod.

Required Fields:

Number "API_Version": The version of the API the mod targets.  
String "Mod_Name": The user displayed name of your mod.  
String "Mod_Version": The user displayed version of your mod.  

Example:

`{"API_Version" : 0, "Mod_Name" : "Boop", "Mod_Version" : "1"}`

Other Fields:

Array "Depends" -- See [Depends.] (https://github.com/Ameliorate/Forgescript/wiki/Declaring-dependencies)