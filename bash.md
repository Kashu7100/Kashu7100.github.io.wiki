### grep phrase in files in a directory

```
grep -nr 'your_string*' .
```

```
-n             Show relative line number in the file
'your_string*' String for search, followed by a wildcard character
-r             Recursively search subdirectories listed
.              Directory for search (current directory)
```

### set CUDA visible device

```
export CUDA_VISIBLE_DEVICES=0,1
```

### count contents in a directory
```
ls | wc -l
```

### Get directory size
```
du -hs /path/to/directory
```

### create symlink of all files in a directory to another
create symlinks from `/foo/*` to `/bar/*`
```
cd /bar
cp --symbolic-link /foo/* .
```

### move all files with the same extension to another folder

```
find /path/to/folder -name *.extension -exec mv "{}" "/new/folder/path" ";"
```

### convert video to mp4

```
for i in "$1"/*.mkv; do
    ffmpeg -i "$i" -c:a aac "${i%.*}.mp4"
done
```