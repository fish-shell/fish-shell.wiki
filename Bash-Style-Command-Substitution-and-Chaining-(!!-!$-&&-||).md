I tried, I really tried to give up bash's history substitution. For the most part, I'm successful, but the 'sudo !!' and 'mkdir ...; cd !$' habits are really strong.

So, while I still use fish's vastly improved command line editing features, I did set up the following:

`> funced fish_user_key_bindings`

```fish
function bind_bang
  switch (commandline -t)
  case "!"
    commandline -t $history[1]; commandline -f repaint
  case "*"
    commandline -i !
  end
end

function bind_dollar
  switch (commandline -t)
  case "!"
    commandline -t ""
    commandline -f history-token-search-backward
  case "*"
    commandline -i '$'
  end
end

function fish_user_key_bindings
  bind ! bind_bang
  bind '$' bind_dollar
end
```

`> funcsave bind_bang bind_dollar fish_user_key_bindings`

The upshot is that !! gets replaced by the previous command, and that !$ gets replaced by the previous command's last argument.

On the one hand, this is far from complete history substitution, just the two features thereof that account for 95% of its use.

On the other hand, it's superior to Bash history substitution in that the replaced text is added immediately to the current command line, and can be edited.

## alternative

    bind \cs 'commandline "sudo $history[1]"'

note the single quote is necessary to prevent `$` substitution from occurring immediately

`!$` is provided already by the `alt+.` keybind. in fish 2.3 you can press `escape+.`.

## Abbr based solution for !! (since 2.2.0)
This runs as a hook after every command and make/replace the abbr !! with "sudo *last ran command*". Then you can just run this abbr by typing `!!<RET>` or let it expand by typing `!!<SPC>`.

```fish
function sudobangbang --on-event fish_postexec
    abbr -g !! sudo $argv[1]
end
```

## Note for vi or hybrid mode
If you are running vi or hybrid mode, you'll need to specify insert mode in the bindings within the `fish_user_key_bindings` file, for example:
```fish
function fish_user_key_bindings
  fish_hybrid_key_bindings
  bind -M insert ! bind_bang
  bind -M insert '$' bind_dollar
end
```



## Getting && and || 

You can add the following keybindings to `.config/fish/functions/fish_user_key_bindings.fish`

These keybindings must be added to the `fish_user_key_bindings` function. 

```fish
 # enable keybindings                                                                                                                                                                                               
function fish_user_key_bindings
  bind "&&" 'commandline -i "; and"'                                                                                                                                                            
  bind "||" 'commandline -i "; or"'
end
```

## getting $$ and $?

These will substitute the correct fish versions of these concepts without you having to type another command.

```fish
# enables $?
function bind_status
  commandline -i (echo '$status')
end


# enables $$
function bind_self
  commandline -i (echo '$fish_pid')
end


# enable keybindings
function fish_user_key_bindings
  bind '$?' bind_status
  bind '$$' bind_self
end
```


**Note that binding "&&" for example; means if you want to insert one "&", you need to press "&" and then something else, since fish will wait for the second "&". This is different from [the bindings for "!!" and such](https://github.com/fish-shell/fish-shell/wiki/Bash-Style-History-Substitution-(!!-and-!$)) because of limitations in fish's `commandline` builtin (it won't print redirections, pipes or backgrounding).**



