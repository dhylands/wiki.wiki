# direnv
If you install direnv then it can be used to automatically enter a python virtual environment, or adjust your `PATH` each time you cd into your git directory.

Install direnv
--------------

`sudo apt install direnv`

Add the following to your `~/.bashrc` file:

`eval "$(direnv hook bash)"`

Automatically enter a python environment each time you cd into your git directory
---------------------------------------------------------------------------------

Edit (or create) your `.envrc` and add the line:

`layout python3`

Now each time you enter the directory containing the `.envrc` file direnv will automatically enter a python virtual environment. The environment variable `${VIRTUAL_ENV}` will contain the location of this virtual environment.

Install different versions of python
------------------------------------

Felix Krull runs a PPA offering basically _any_ version of Python.

`sudo add-apt-repository ppa:deadsnakes/ppa sudo apt-get update`

Now you can install pretty much any version of python. Be sure to install the `-venv` package for the same version

`sudo apt-get install python3.8 python3.8-venv python3.8-dev`

Control the version of python used in your venv
-----------------------------------------------

Instead of using `layout python3` in the `.envrc` file, use `layout python python3.8` to select python3.8 for this virtual environment.

You can also integrate [pyenv and direnv](https://www.digitalocean.com/community/tutorials/how-to-manage-python-with-pyenv-and-direnv) together, although I found I prefer using the deadsnakes repository since everything is pre-compiled.

Automatically add directories to your PATH
------------------------------------------

Edit (or create) `.envrc` and add the line:

`PATH_add ${PWD}/sysscripts/docker-helpers`

The `${PWD}` will refer to the directory containing the .envrc file.

Run `direnv allow`
------------------

Each time you change your `.envrc` you also need to run `direnv allow` to allow it to be used.

Make your prompt reflect the python virtual env
-----------------------------------------------

When using normal venv, your prompt is updated when you activate the virtual environment. You can make a similar looking adjustment to your prompt by adding something like the following to your `~/.bashrc` file:

```text-plain
show_virtual_env() {
    if [[ -n "${VIRTUAL_ENV}" && -n "${DIRENV_DIR}" ]]; then
        echo "($(basename -- ${DIRENV_DIR})) " 
    fi
}
export -f show_virtual_env
PS1='$(show_virtual_env)'${PS1}
```