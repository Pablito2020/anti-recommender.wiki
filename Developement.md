## Development environment

We use [nix](https://nixos.org/) as the build tool of the project. You can use the development environment we provide with:

```
$ nix develop
```

And with this you enter a shell which has:

* Git-hooks for each commit (mypy, eslint, standard-commits, etc)
* The build tools necessary for each sub-project
* Commands pre-installed for setting up necessary services (you can see them executing "menu" inside the shell)

### Lint files

You can lint files with:

```
$ nix fmt
```

Although it automatically formats the files on each commit.

### Build
You can see the build options under:
```
$ nix flake show
```
Each sub-project can build a docker image, his static files, etc. For example, for building the backend docker image execute:

```
$ nix build .#backend
``` 

## Spotify credentials

Our credentials for the project live inside the credentials file, which is encrypted with [git-crypt](https://github.com/AGWA/git-crypt) with our own gpg keys. So, if you're one of the main developers, you can see the files with:

```bash
$ git-crypt unlock
```
