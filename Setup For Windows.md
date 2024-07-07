# Windows Setup Help

---

Expanded on  this [Mian site](https://github.com/Clayton-TV/claytontv?tab=readme-ov-file#install-instructions)

for windows from start to finish how to get up and running on windows 

> Note on the document if you see **XXXX** or some that looks like it was **redacted** it is just the users name of the PC that I got the screenshots from you will have yours in there insted of blank space  

---

# Table of contents

* [what programs you will need](https://github.com/Clayton-TV/claytontv/wiki/Setup-For-Windows#what-programs-you-will-need-1)
    * [Installing programs hints](https://github.com/Clayton-TV/claytontv/wiki/Setup-For-Windows#installing-programs-hints-1)
        * [Python](https://github.com/Clayton-TV/claytontv/wiki/Setup-For-Windows#python-1)
        * [Nodejs](https://github.com/Clayton-TV/claytontv/wiki/Setup-For-Windows#nodejs-1)
        * [Visual Studio Code](https://github.com/Clayton-TV/claytontv/wiki/Setup-For-Windows#visual-studio-code-1)
        * [Visual Studio Extensions](https://github.com/Clayton-TV/claytontv/wiki/Setup-For-Windows#visual-studio-extensions)
        * [Git Install for Visual Studio](https://github.com/Clayton-TV/claytontv/wiki/Setup-For-Windows#git-install-for-visual-studio-code)
        * [Desktop.github](https://github.com/Clayton-TV/claytontv/wiki/Setup-For-Windows#desktop-github-app)
        * [Pycharm Community](https://github.com/Clayton-TV/claytontv/wiki/Setup-For-Windows#pycharm-community-1)
* [Add to environment variables windows](https://github.com/Clayton-TV/claytontv/wiki/Setup-For-Windows#add-to-environment-variables-windows-1)
* [How to Start the server locally](https://github.com/Clayton-TV/claytontv/wiki/Setup-For-Windows#how-to-start-the-server-locally-1)
* [Troubleshooting](https://github.com/Clayton-TV/claytontv/wiki/Setup-For-Windows#how-to-start-the-server-locally-1) 

---

## what programs you will need

[python](https://www.python.org/downloads/release/python-3123/ )

[nodejs](https://nodejs.org/en/download/prebuilt-installer)

[Visual Studio Code](https://code.visualstudio.com/)

[desktop.github](https://desktop.github.com/)

[Pycharm Community](https://www.jetbrains.com/toolbox-app/)

---

### Installing programs hints

#### Python

Python 3.12.3 is what we are using right now though any new version should work 

![Install Python 3.12.3 options](image.png)

![Setup was successful (disable path length limit) ](image-1.png)

![Setup was successful](image-2.png)

#### Nodejs

Node.js v20.15.0 (LTS) is what we are using right now though any new version should work 

![Setup for Node.js](image-3.png)

![Install chocolatey](image-31.png)

>You can in chocolatey if you are experienced in it for this we will not install it

![Node.js installed](image-5.png)

#### Visual Studio Code
Extension in visual studio for this project that you will need

![Visual Studio Optional install tags](image-6.png)

![Visual Studio ready to run](image-7.png)

##### Visual Studio Extensions

batisteo.vscode-django

davidanson.vscode-markdownlint

ms-python.debugpy

ms-python.python

shd101wyy.markdown-preview-enhanced

Vue - Official

Tailwind CSS IntelliSense

#### Git Install for Visual Studio Code

this may come up when you are setting up Visual Studio for the frsit time 

[git website](https://git-scm.com/book/en/v2\Getting-Started-Installing-Git)

[Windows download Page](https://git-scm.com/download/win)

![alt text](image-8.png)

![alt text](image-9.png)

>When you get to this screen you can use Vm if that is your personal preference  
![alt text](image-10.png) 

we will be useing Visual studio code option
![alt text](image-32.png)

![alt text](image-11.png) 

![alt text](image-12.png)

![alt text](image-13.png)

![alt text](image-14.png)

![alt text](image-15.png)

![alt text](image-16.png)

![alt text](image-17.png)

![alt text](image-18.png)

![alt text](image-19.png)

![alt text](image-20.png)

then click install

#### Desktop Github app

![alt text](image-21.png)

sing in then That is it all setup for it 

#### Pycharm Community

![alt text](image-22.png)

---

## Add to environment variables windows

> These steps might not be necessary if you don't let node install more tools **(e.g chocolatey)** for it

into Path for the user and for the system Path

add this line C:\Users\XXXX\AppData\Local\Programs\Python\Python312\Scripts\
add this line C:\Users\XXXX\AppData\Local\Programs\Python\Python312\

then move them up to the top of the paths on the main box

How to edit them 
Search for “Edit the system environment variables”
![alt text](image-23.png)

then in Path for both User/System edit then add the path in 
![alt text](image-24.png)

Once you have done this you should be good to go.

---

## How to Start the server locally
C:\Users\XXXX\Clayton New Website\claytontv
cmd in the Address bar
![alt text](image-25.png)

Then press enter
CMD will pop up 
In the terminal
Enter
```
pipenv shell
```
should look something like this 
![alt text](image-26.png)

then run 
```
python manage.py runserver
```
![alt text](image-27.png)

then open a new terminal
![alt text](image-28.png)

then enter 
```
npm run dev
```
should look something like this
![alt text](image-29.png)

then go to this web link 
[localhost](http://localhost:8000/)  (which is http://localhost:8000/ ) 

it should something like this 
![alt text](image-30.png) 

Then  add / to  http://localhost:8000/ and type what page to go to that you would like to view

An example of this is this [http://localhost:8000/==getinvolved/updates==](http://localhost:8000/getinvolved/updates)

That is you all set

---

## Troubleshooting 
Will be added to this when they come up :)
