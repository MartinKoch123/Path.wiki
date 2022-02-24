# Path documentation

The Path repo consists of the two classes `File` and `Folder` which represent file and folder paths, respectively.

Construct `File` and `Folder` objects by providing the constructors with one or multiple arguments of type `string` vector, `char` vector, `cell` of `string` or `char` vectors. The paths may contain path separator characters.

Example:
```Matlab
>> files = File(["models\FlyingCar.slx", "models\DrivingPlane.slx", "..\Docs\StateSecrets.pdf", "C:\Skynet.exe"])

     File("models\FlyingCar.slx")
     File("models\DrivingPlane.slx")
     File("..\Documents\StateSecrets.pdf")
     File("C:\Skynet.exe")
```

The objects allow you to use the methods listed below.

Example:
```Matlab
>> files.whereExtensionIs(".slx").stem

    "FlyingCar"    "DrivingPlane"
```


## Reference

### Type conversions 

| Class | Method | Description | Return type
|-|-|-|-|
| `File`/`Folder` | `string`| Convert to string | `string `|
| `File`/`Folder` | `char` | Convert to char array | `char `|
| `File`/`Folder` | `cellstr` | Convert to cell of char arrays | `cell `|

### Properties

| Class | Method | Description | Return type
|-|-|-|-|
| `File`/`Folder` | `name` | File or folder name without directory | `File`/`Folder` |
| `File`/`Folder` | `parent` | Parent directory | `Folder` |
| `File`/`Folder` | `root` | First directory element of absolute paths | `Folder` |
| `File` | `stem` | File name without extension | `string` |
| `File` | `extension` | File extension | `string` |
| `File`/`Folder` | `parts` | Split path into list comprising root, folders and name | `string` |
| `File`/`Folder` | `strlength` | Number of characters in the path string | `double` |
| `File`/`Folder` | `absolute` | Absolute path assuming the current working directory as reference | `File`/`Folder` |
| `File`/`Folder` | `relative` | Path relative to reference directory | `File`/`Folder` |
| `File`/`Folder` | `hasName`, `hasNotName` | Whether name matches pattern | `logical` |
| `File`/`Folder` | `hasParent`, `hasNotParent` | Whether parent directory matches pattern | `logical` |
| `File`/`Folder` | `hasRoot`, `hasNotRoot` | Whether root matches pattern | `logical` |
| `File` | `hasStem`, `hasNotStem` | Whether file name without extension matches pattern | `logical` |
| `File` | `hasExtension`, `hasNotExtension` | Whether extension matches pattern | `logical` |
| `File`/`Folder` | `isAbsolute`, `isRelative` | Whether path is absolute or relative | `logical` |

### Join
| Class | Method | Description | Return type
|-|-|-|-|
| `Folder` | `/`, `\`, `append` | Join paths. Deduce if file or folder. | `File`/`Folder` |
| `Folder` | `appendFile` | Join folder and file path. | `File` |
| `Folder` | `appendFolder` | Join two folder paths. | `Folder` |

### Edit
| Class | Method | Description | Return type
|-|-|-|-|
| `File`/`Folder` | `setName` | Set file or folder name without directory | `File`/`Folder` |
| `File`/`Folder` | `setParent` | Set parent directory | `File`/`Folder` |
| `File`/`Folder` | `setRoot` | Set first directory element | `File`/`Folder` |
| `File` | `setStem` | Set file name without extension | `File` |
| `File` | `setExtension` | Set file extension | `File` |
| `File`/`Folder` | `addSuffix` | Add string to the end of the path | `File`/`Folder` |
| `File` | `addStemSuffix` | Add string to the end of the file stem | `File` |

### Compare
| Class | Method | Description | Return type
|-|-|-|-|
| `File`/`Folder` | `==`, `eq` | Whether path strings are equal | `logical` |
| `File`/`Folder` | `~=`, `ne` | Whether path strings are unequal | `logical` |

### Filter 
| Class | Method | Description | Return type
|-|-|-|-|
| `File`/`Folder` | `whereNameIs`, `whereNameIsNot` | Select paths where name matches pattern | `File`/`Folder` |
| `File`/`Folder` | `whereParentIs`, `whereParentIsNot` | Select paths where parent directory matches pattern| `File`/`Folder` |
| `File`/`Folder` | `whereRootIs`, `whereRootIsNot` | Select paths where root matches pattern | `File`/`Folder` |
| `File` | `whereStemIs`, `whereStemIsNot` | Select paths where stem matches pattern | `File` |
| `File` | `whereExtensionIs`, `whereExtensionIsNot` | Select paths where extension matches pattern | `File` |

### File system interaction
| Class | Method | Description | Return type
|-|-|-|-|
| `File`/`Folder` | `exists`| Whether file or folder exists in filesystem | `logical` |
| `File`/`Folder` | `mustExist` | Raise error if file or folder does not exist | - |
| `File`/`Folder` | `dir` | Wrapper for built-in [`dir`](https://www.mathworks.com/help/matlab/ref/dir.html) | `struct` |
| `File`/`Folder` | `modifiedDate` | Date and time of last modification | `datetime` |
| `File` | `createEmptyFile` | Create an empty file | - |
| `File` | `fopen` | Wrapper for built-in [`fopen`](https://www.mathworks.com/help/matlab/ref/fopen.html) | `double`; `char` |
| `File` | `open` | Open file and return file ID and `onCleanup` object, which closes the file on destruction. Create parent folder if necessary. Raise error on failure. | `double`; `onCleanup` |
| `File` | `readText` | Read text file | `string` |
| `File` | `writeText` | Write text file | - |
| `File` | `copy` | Copy file to new file path | - |
| `File` | `copyToFolder` | Copy file to folder preserving the file name | - |
| `File` | `move` | Move file to new file path (rename) | - |
| `File` | `moveToFolder` | Move file to folder preserving the file name | - |
| `File` | `delete` | Delete file if it exists | - |
| `File` | `bytes` | File size in bytes | - |
| `Folder` | `cd` | Wrapper for built-in [`cd`](https://www.mathworks.com/help/matlab/ref/cd.html) | `Folder` |
| `Folder` | `mkdir` | Create folder if it does not already exist | - |
| `Folder` | `listFiles` | List files in that folder | `File` |
| `Folder` | `listDeepFiles` | List files in that folder and all subdirectories | `File` |
| `Folder` | `tempFile` | Append random unique file name | `File` |
| `Folder` | `rmdir` | Wrapper for built-in [`rmdir`](https://www.mathworks.com/help/matlab/ref/rmdir.html) | - |


### Array
| Class | Method | Description | Return type
|-|-|-|-|
| `File`/`Folder` | `isEmpty` | Check if array is empty | `logical` |
| `File`/`Folder` | `count` | Number of elements | `double` |
| `File`/`Folder` | `sort` | Sort by path string | `File`/`Folder`; `double` |
| `File`/`Folder` | `unique_` | Wrapper for built-in [`unique`](https://www.mathworks.com/help/matlab/ref/unique.html) | `File`/`Folder`; `double`; `double` |
| `File`/`Folder` | `deal` | Distribute array objects among output arguments | `File`/`Folder`; `File`/`Folder`; ... |

### Factories
| Method | Description | Return type
|-|-|-|
| `Folder.current` | Current working directory; wrapper for built-in [`pwd`](https://www.mathworks.com/help/matlab/ref/pwd.html) | `Folder` |
| `Folder.home` | User home directory | `Folder` |
| `Folder.temp` | Temporary folder; wrapper for built-in [`tempdir`](https://www.mathworks.com/help/matlab/ref/tempdir.html) | `Folder` |
| `File.temp` | Random unique file in temporary folder; wrapper for built-in [`tempname`](https://www.mathworks.com/help/matlab/ref/tempname.html) | `Folder` |
| `File.ofMatlabElement` | Path of Matlab file on the Matlab search path | `File` |
| `Folder.ofMatlabElement` | Folder of Matlab file on the Matlab search path | `Folder` |
| `File.ofCaller` | Path of Matlab file executing this method | `File` |
| `Folder.ofCaller` | Folder of Matlab file executing this method | `Folder` |

### Other
| Class | Method | Description | Return type
|-|-|-|-|
| `File`/`Folder` | `disp` | Display in console | - |
| `File`/`Folder` | `help` | Open documentation web page | - |