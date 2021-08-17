### move all files with the same extension to another folder

```
find /path/to/folder -name *.extension -exec mv "{}" "/new/folder/path" ";"
```