### create new session

```
tmux new -s name
```

### list sessions

```
tmux ls
```

### attach session 

```
tmux a -t name
```
### delete session

```
tmux kill-ses -t name
```

### split panes
* horizontal split: `ctrl+b`+`%`
* vertical split: `ctrl+b`+`"`

### move between panes
* left: `ctrl+b`+`{`
* right: `ctrl+b`+`}`

### set mouse scrolling
`ctrl+b`+`:`
```
setw -g mouse on
```

### select client window
press `CTRL-B` + `SHIFT-D` to choose which client you want to detach from the session. 