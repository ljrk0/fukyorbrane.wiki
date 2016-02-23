* `progs[prog][proglens[prog]]`: commands, where `prog` is # of `progs`, and `proglens` the length of it.
* `progMods[prog][proglens[prog]]`: also commands, uncommited.
* `progSpent[prog][proglens[prog]]`: Boolean?. Specifies whether command is already "spent"?
* `procpptrs[proc]`: Range from [0..`proglens[prog]`], specifies where process `proc` is in it's program.