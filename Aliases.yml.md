The aliases file is super simple. Just put your aliases as list, and the plugin will then use them.
The aliases work with the set prefix in the config.

````#!verify command
verify:
  - "sync"
#!update command
update:
  - "roleUpdate"
#!unlink
unlink:
  - "unsync"
#!help
help:
  - "dbverifier"
#!info
info:
  - "information"
````