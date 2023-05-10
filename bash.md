### get ip address 

```bash
hostname -I | cut -d' ' -f1
```

### grep phrase in files in a directory

```
grep -nr 'your_string*' .
```

```
-n             Show relative line number in the file
-r             Recursively search subdirectories listed
'your_string*' String for search, followed by a wildcard character
.              Directory for search (current directory)
```

### count contents in a directory
```
ls | wc -l
```

### get directory size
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

### set CUDA visible device

```
export CUDA_VISIBLE_DEVICES=0,1
```

## Shell Scripting
### command line arguments

* command line arg
```
VARIABLE="${1:-$DEFAULTVALUE}"
```
* named args
```
while [ $# -gt 0 ]; do
   if [[ $1 == *"--"* ]]; then
        v="${1/--/}"
        declare $v="$2"
   fi
  shift
done
```
pass it like `--p_out /some/path --arg_1 5` and then in the script you can use `$arg_1` and `$p_out`.

### formatting
* horizontal line
```
printf '%*s\n' "${COLUMNS:-$(tput cols)}" '' | tr ' ' -
```

### for loop
loop for int `..STEP` is optional
```
for i in {START..END..STEP}
do
   echo "Welcome $i times"
done
```

loop for float
```
for i in $(seq START STEP END)
do
     echo $i
done
```

A representative three-expression example:
```
for (( c=1; c<=5; c++ ))
do  
   echo "Welcome $c times"
done
```

Following shell script will go though all files stored in /etc directory.
```
for file in /etc/*
do
   echo $file
done
```