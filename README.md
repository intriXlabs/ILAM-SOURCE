# ILAM-SOURCE
A lightweight, cross-platform application manager for distributing and installing C/C++ projects through GitHub repositories, automated installers, and a simple Python-based interface.

## what is ILAM?
ILAM: intrixlabs application manager.

i made it because of a serious porblem that i face during my work.. so what was the problem?

### problem:
c/c++ developers always face a problem - **Distribution of their products**. and the kind of products i talking about is compiled binaries, codes and all that is multiprocess long and hard to manage.. like even basic code needs a specific series of commands and execution. such as
```
compile code
execute it
```

but then it becomes a tangled mess, why would anyone find code, then open terminal and all. like process becomes
```
git clone repo
open terminal
cd into repo
compile code command
execute code command
```

it ruins the user experience and makes it worst.. i myself had faced same issue for months.. then i thought of special solutions like **sudo apt install** or **sudo snap install** but apt takes too much time to get approved and mostly very hardcore for beginers and snap itself is bloated and slow according to many devs so it don't deserve much of attention in this case..

### how i solved it?
i first tried **pip** which is very good manager for python but the issue was **it is python only** and i needed something for c/c++ only.. now what? either i have to connnect c/cpp to python but issue is i have to give binary of both and scan os and more.. so again a big headache.. 

but i known one feature of bash which is **bash scripts** and i start giving it with each my project for windows and linux.. but even it takes arround 7 steps.. 

so it again failed for good..

## solution?
i did tried something strange and end up making architecture as a c/cpp developer distributing my products and projects i cccan admire.. so my architecture was it

```
pip -> my manager -> bash
```

thing is what it is doing. there are two parts

### PIP:
help installing my manager that is made in python itself. with a easy command **pip install intrixlabs-ilam** and it will install my manager in any system windows/linux/mac..

### ilam:
now my manager can extract the database which is in this same repo i using publically because all my projects are open source mostly.. so my manager update it's local db.json.. then it uses a specific directory it made for both windows and linux and mac also.. then it check and update what is available and not.. 

later it have direct link of my repos

what it does is
- git clone repo
- cd into repo
- execute bash script for that repo (after check OS it select wether to use .sh or .bat)
- runs the installer (installer does execute commands for linux and windows both.. and alias at same time..)
- if anything remain then it tell user to execute manually
- everything is setup and ready to use..

all of these happens in just one command **ilam install <project_name>** and it will do everything for you..
as well as uninstall, etc so for user it's just two steps

pip -> ilam -> download whatever the like

## How to develop the system like ilam?
i giving both markdown files - recipie and design.
just use an AI or develop it yourself..

[recipie.md](RECIPIE.md) - how to develop it and what to do next
[design.md](DESIGN.md) - how it works and what is the architecture of it

## features of manager?
- os selection
- bash script installation
- aliasing
- self automated file extraction and databse integration

you just add the data into db.json you using online and it will automatically update the local db.json and then install it for user.. so you don't need to worry about anything.. just add the data into db.json and it will do everything for you..