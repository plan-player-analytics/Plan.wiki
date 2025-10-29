![Plan Header](https://raw.githubusercontent.com/plan-player-analytics/drawio-diagrams-storage/master/image/header/main-header-Plan.jpg)
# Html Customization

> a File difference tool branch can be used for diffs on GitHub: 
> [View the HTML branch](https://github.com/plan-player-analytics/Plan/tree/html)

The web pages of the plugin can be completely customized.

This means that you can add a links to important pages related to your server, change layout to some extent and more customization than bare config settings allow.

Page version: **5.6 build 2959**

There is [a video that covers the steps in this wiki article](https://www.youtube.com/watch?v=DPSgzkoxVw8)

### Table of contents

- 🏁 Goals
- ✔️ Requirements
- ⚙️ Preparing for modifying React-bundle
- 🏗️ Using a customized bundle
- 👓 Tools that help with modifications
- 🗳️ Migration Examples

## 🏁 Goals of the new Customization environment

These goals were kept in mind when implementing the new customization system

- Allow anything to be changed
- Allow keeping customized files up-to-date with latest Plan changes, using git
- Keep installation of extra tools to a minimum

## ✔️ Requirements

Following software needs to be installed on the PC you're editing the files with before you can start customizing

- Java Runtime (Minimum Java 21)
  - https://jdk.java.net/
- Git
  - https://git-scm.com/downloads

> 💭 **Why is this software needed?**
> 
> - Java 21 is needed to run Gradle, which runs and downloads all tools needed for building the React bundle, so that you don't need to install any of them.
> - Git is needed to easily get latest version of the source files so you can edit them, and gradle configuration so that the tools work.

## ⚙️ 1.0 Prepare for modifying the React-bundle

### 1.1 Open command prompt / terminal

Navigate to a suitable folder and run the following on your command prompt/terminal.

On windows you can right-click in a folder and 'Git bash here'
![image](https://user-images.githubusercontent.com/24460436/216808718-41dd0840-6c8c-4ae7-a97e-7184aef4b817.png)

### 1.2 Clone Plan-repository

Run this on the terminal to get the React-bundle
```
git clone https://github.com/plan-player-analytics/Plan.git
```

The react files will be placed in `{command execution directory}/Plan/Plan/react`.  
Navigate there using
```
cd ./Plan/Plan/react
```

## 🏗️ 2.0 Using a new customized bundle

After you have made your modifications to the react bundle, you need to build it and place it to the Plan public_html folder so that it is used by Plan.

### 2.1 Build a new React-bundle

in the folder `Plan/react` run:
```
./buildBundle.sh
```
or on Windows you can click `buildBundle.bat`  
![image](https://user-images.githubusercontent.com/24460436/216808917-baa07bcb-c369-49d8-b676-f950232ac870.png)

### 2.2 Copy the new bundle to Plan public_html folder

- The built bundle should now be in `Plan/react/dashboard/build`
- On your server there is a `/plugins/Plan/public_html` folder.
  - This folder is configurable with `Webserver.Public_html_directory` config setting
  - If this folder has not been created, create it manually.

Copy files inside `Plan/react/dashboard/build` to `/plugins/Plan/public_html`  
![image](https://user-images.githubusercontent.com/24460436/216809059-8cf9bef8-9f39-4aa0-b570-dee613d4fd31.png) ➡️ 
![image](https://user-images.githubusercontent.com/24460436/216809080-321e4f68-beb8-4c46-b931-9fc998a6870e.png)

This will override the default bundle inside Plan.jar

## 👓 Development tools to help see what you're doing

These tools help you make modifications to the React bundle by opening a browser window that updates every time you change the files.

### ⚙️ Configure Plan address for development

Open `Plan/react/dashboard/package.json` and change `"proxy"` to the address of your Plan webserver

![image](https://user-images.githubusercontent.com/24460436/216809348-be6881c6-9874-42e9-9f61-76ad177a2822.png)

The webserver can be anywhere (Even on your currently running Plan instance)

### Start react development server

in the folder `Plan/react` run:
```
./devServer.sh
```
or on Windows you can click `devServer.bat`  

A browser will open with localhost:3000 as the address. Any changes you make to the react files will automatically be visible here.

⚠️ **Important** After you're done with your modifications, do steps 2.1 - 2.2 to get your new react bundle into use!

### Updating your files when updating Plan

When Plan updates, the files can change. You can use git to update your files to newest version while preserving your modifications.

in the folder `Plan/react` run:
```
git pull --rebase
```
This will update all files to newest version while keeping your changes on top.

If this fails, run
```
git add -A
git commit -m "My changes"
git pull --rebase
```
You may need to fix conflicts if a line in the files was modified by you and Plan developers. You can use following command to keep track if you have fixed them.
```
git status
```

# 🗳️ Examples

## Changing favicon.ico

- Place your custom favicon.ico directly to `public_html` folder

## Changing Plan logo

- Replace `Plan/react/dashboard/src/Flaticon_circle.png` with your logo image
- Build the bundle and place it to `public_html` folder (Steps 2.1 - 2.2)

## Adding new link to the sidebar on all pages

- Open `Plan/react/dashboard/src/views/layout`
- Open any of the `___Page.js` files and look for `const items`
- Add a new entry to the list `{name: 'My link', icon: faGoogle, href: "https://www.google.com", external: true},`
![image](https://user-images.githubusercontent.com/24460436/216810202-f7c10596-cc92-467f-a7ca-20f74147bd44.png)
  - (Remember to add import for the new icon, icon list can be found https://fontawesome.com/search?o=r&m=free)
![image](https://user-images.githubusercontent.com/24460436/216810179-206ca379-f50c-495d-b728-b6c7d9c9dd39.png)
  - `{}` will render a divider and anything without a `href` will add a header on the sidebar  
![image](https://user-images.githubusercontent.com/24460436/216810226-913c4c21-5f27-4fee-aa30-29781fabed35.png)

## Changing color scheme

Version 5.7 onwards, the theme system can be used to change colors and this is no longer required: https://github.com/plan-player-analytics/Plan/wiki/Themes

- Most colors are stored in style.css  
![image](https://user-images.githubusercontent.com/24460436/216810335-91947e83-73f5-4912-996c-9c230228ec90.png)

## Something else?

- Feel free to ask in https://github.com/plan-player-analytics/Plan/discussions/categories/apis-and-development or on Discord https://discordapp.com/invite/yXKmjzT