### To Fix The SSH Bug

Create a file at `~/.ssh/config` then add this command:

```
Host *
  SetEnv TERM=xterm-256color

```
