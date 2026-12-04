# x-dock
A utility for creating a standardized Docker development environment for a specific application. Bring the
environment up quickly and connect to it over SSH or VS Code Remote.

Why does a developer need a Docker environment?
- Reproducibility: after a change of OS or computer the working environment is restored by one command.
- Consistency: all file paths and dependencies are fixed and known in advance.
- Ready to work: everything needed is configured out of the box.
- Isolation: the development environment does not clutter the host system.
- Synchronization: the whole team uses identical settings regardless of the configuration of personal PCs.

# Instructions

## Creating your own my-app-dock
This part is the core and is meant to be included into every my-app-dock as a submodule.
Instead of `x` in "x-dock" the name of your application is used.

- Create the project folder and initialize the repository: `git init`.
- Add the core as a submodule: `git submodule add https://github.com/AIG-Livny/x-dock.git common`
- Copy the file structure from the `example` folder.
- Adjust the configuration to your needs.
- Run `./dock install`, after that the global `my-app-dock` command appears in the system.

The full list of commands is printed by `my-app-dock help`.

## First use

Before you start, prepare the image:

- Build the image with `my-app-dock makeimg` (or get a ready one from colleagues).
- Switch to the folder of the main application.
- Start the environment with `my-app-dock ins`.
- `ins` (instance) is a function in your own code that deploys the container.

## Everyday use

- `my-app-dock ins` opens a terminal in a started container.
- Or connect to the VSCode server
- `my-app-dock clean` removes all containers owned by `my-app-dock`, `my-app-dock kill [id]` removes a specific one

## Development
If the image has to be rebuilt often, use apt-cacher-ng, a caching proxy for Ubuntu packages. On the host:
```
sudo apt install apt-cacher-ng
```
Everything comes up automatically and x-dock picks the proxy up during the next `apt install` inside the
container. What has been cached can be seen in /var/cache/apt-cacher-ng

## Conventions
Everything the tool writes to the console — help strings, messages, errors — is in English, regardless of
the language used in the code comments.
