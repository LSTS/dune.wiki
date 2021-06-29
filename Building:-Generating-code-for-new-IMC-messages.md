Clone the IMC repository inside the DUNE build directory. Change the branch to the one intended. The imc folder must be named "IMC".
Then, in the build directory run:

```sh
make imc
```

You should then commit all the changed files observing the rules in [[Git: Commit Messages]].

`Note: If seems not to work, please check on your terminal if 'python' command exists. If not please install Python, or if is already installed as 'python2' or 'python3' commands, to fix this in Ubuntu install 'sudo apt install python-is-python3'` 