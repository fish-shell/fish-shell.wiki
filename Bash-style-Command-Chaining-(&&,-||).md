## Getting && and || in fish shell

You can add the following keybindings to `.config/fish/functions/fish_user_key_bindings.fish`

These keybindings must be added to the `fish_user_key_bindings` function. 

```fish
 # enable keybindings                                                                                                                                                                                               
function fish_user_key_bindings
  bind "&&" 'commandline -i "; and"'                                                                                                                                                            
  bind "||" 'commandline -i "; or"'
end
```

### Note that binding "&&" for example; means if you want to insert one "&", you need to press "&" and then something else, since fish will wait for the second "&". This is different from [the bindings for "!!" and such](https://github.com/fish-shell/fish-shell/wiki/Bash-Style-History-Substitution-(!!-and-!$)) because of limitations in fish's `commandline` builtin (it won't print redirections, pipes or backgrounding).