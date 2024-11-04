Hello! This repository includes the files for the Portal Poster Repository project. It documents posters, warning signs, etc. The project needs help documenting posters and signs from:
- Portal 2
- Portal
- Half-Life 2
- Half-Life 2: Episode 1
- Half-Life 2: Episode 2
- [Mind Escape](https://moddb.com/mods/mind-escape)

## More info about the project
This project aims to help Source Engine mappers search for signage for their maps. Most signs have arbitrary names, for example `signage/sign_warning002c`. This makes it hard to look for a specific texture if you're looking for. This project allows you to search for such textures by the words written on them. For example, you can enter "warning" and get all the warning signs.

# Getting started
First of all, you will need to [download the latest version of executable-data-packer](https://github.com/electrovoyage/executable-data-packer/releases/latest). This program is needed to package up every asset so that only one file download is required on app startup.

After downloading the above program, clone this repository into a folder. You can do this in one of two ways:
- Click **Code** and then click the option to open the repository in your editor of choice, e.g. Visual Studio or GitHub Desktop.
- Run `git clone "https://github.com/electrovoyage/cdn.git"`

For testing, you will also need to clone [another repository](https://github.com/electrovoyage/portal-poster-repository). You will need Python 3.12+ and the following modules:
- `ttkbootstrap`
- `tkinter`
- `requests`

## Documenting posters
Time for the actual poster part of the project.
