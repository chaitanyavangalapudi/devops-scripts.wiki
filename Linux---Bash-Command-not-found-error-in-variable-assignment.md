Code snippet

script.sh

```
#! /bin/bash

now = $(date +"%d_%m_%Y");
echo $now;
```

throws error when run

```
./script.sh: line 3: 27_03_2019: command not found
```

To solve this problem, remove spaces surrounding your assignment.

```
#! /bin/bash

now=$(date +"%d_%m_%Y");
echo $now;
```

### Scenario #1 When you write:  STR = "foo"
bash tries to run a command named STR with 2 arguments (the strings '=' and 'foo')

### Scenario #2 When you write: STR =foo
bash tries to run a command named STR with 1 argument (the string '=foo')

### Scenario #3 When you write: STR= foo
bash tries to run the command foo with STR set to the empty string in its environment.

* The first command is exactly equivalent to: STR "=" "foo"
* The second is the same as STR "=foo"
* Tnd the last is equivalent to STR="" foo


***

**References:**

* https://stackoverflow.com/questions/2268104/command-not-found-error-in-bash-variable-assignment
* https://stackoverflow.com/questions/21612980/why-is-usr-bin-env-bash-superior-to-bin-bash/21613044#21613044
* https://stackoverflow.com/questions/26971987/assignment-of-variables-with-space-after-the-sign
