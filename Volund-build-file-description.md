Builder file example

```
{
  "Builder": 
  {
    "OS": "Auto",
    "compiler": "g++",
    "mainExecutable": "Test",
    "mainFolder": "Build",
    "mainSharedLibsFolder": "SharedLibs",
    "executables": [],
    "staticLibs": [],
    "sharedLibs": [],
    "externIncludes": [],
    "compilerFlags": [],
    "fullStatic": false
  }
}

```

Executable, shared library and static library   
In JSON: "Executable", "SharedLib", "StaticLib"

```
{
  "SharedLib": 
  {
    "targetName": "SharedLibName",
    "srcExtension": ".cpp",
    "outFolder": "Bin",
    "staticLibsDeps": [],
    "sharedLibsDeps": [],
    "excludeSrc": [],
    "srcFolders": ["."],
    "headersFolders": ["."],
    "internLibs": [],
    "externIncludes": [],
    "externLibs": [],
    "compilerFlags": []
  }
}
```