Information about the structure of a mod .zip file is located here.

/modinfo.json -- Information about the mod is here. [See modinfo.json.] (https://github.com/Ameliorate/Forgescript/wiki/modinfo.json)

/src/*.js -- Every .js file in this folder is executed in the same context with no order. Everything should be in functions or only depend on other things in the file.

/resources/* -- Every file in this is loaded into the classpath and is usable by both the mod and minecraft.