Step by step instalation for windows explained by [@mladjone](https://github.com/mladjone)
  
 > #### If you are planing to use WEB-STARTIT-KIT, follow all the steps bellow EXCEPT for each configuration with "(do this EVERY time you're starting a NEW project)" line.
  
### INSTALATION OF NODEJS, NPM & GIT  
**1** Goto: [nodejs.org](nodejs.org)  
**2** Click: v4.4.7 LTS (downloading nodejs)  
**3** Instal nodejs by clicking on a previously downloaded file  
**4** Open command prompot: Go to START > RUN > type: cmd
**5** In cmd type: ```node -v``` (checking the version of nodejs [it must be present and higher than 4.0.0])  
**6** In cmd type: ```npm install npm -g``` (instaling newest version of npm)  
**7** In cmd type: ```npm -v``` (checking the version of npm [it must be present and higher than 3.5.0])  
**8** In cmd type: ```npm init -y```  
it should display:  
``` 
   "name": "your user name",  
   "version": "1.0.0",  
   "description": "",  
   "main": "index.js",  
   "scripts": {  
      "test": "echo \ "Error: no test specified\" && exit 1"  
   },  
   "keywords": [],  
   "author": "",  
   "license": "ISC"   
```  
**9** In cmd type: ```npm help json``` (otvara stranicu na netu sa objasnjenjima vezanim za json)  
**10** goto: [git-scm.com ](git-scm.com )  
**11** click: Downloads for Windows (downloading git)  
**12** instal git by clicking on a previously downloaded file  
      after instaling git:  
	git instalation comes with "Git Bash" program (if you havent changed options in wizadr instalation of git)  
	Git Bash is simmilar to Command Prompt  
**13** open Git Bash i.e. mingw64 or whatever terminal Git Bash instaled (cmd-Command Prompt is default terminal of Windows OS)  
**14** in mingw64 type: ```git --version``` (checking the version of git [it must be present and higher than or equal to 2.9.0])  
  
### FIRST TIME GIT SETUP  
######(read: https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup OR follow steps from 15-18 for windows x64 os)  
**15** in mingw64 type: ```git config --global user.name "Your User Name"``` (creating your identity [if you pass the --global option you should do this only once])  
**16** in mingw64 type: ```git config --global user.email johndoe@example.com``` (creating your identity [if you pass the --global option you should do this only once])  
**17** in mingw64 type: ```git config --global core.editor "'C:/Program Files/Sublime Text 3/sublime_text.exe' -multiInst -nosession"``` (configure text editor that you use)  
**18** in mingw64 type: ```git config --list``` (checking your settings)  
      it should display: 
```
	core.symlinks=false  
	core.autocrlf=true  
	core.fscache=true  
	color.diff=auto  
	color.status=auto  
	color.branch=auto  
	color.interactive=true  
	help.format=html  
	http.sslcainfo=C:/Program Files/Git/mingw64/ssl/certs/ca-bundle.crt //your .crt file path  
	diff.astextplain.textconv=astextplain  
	rebase.autosquash=true  
	user.name=Your User Name // your user name  
	user.email=johndoe@example.com // your email  
	core.editor='C:/Program Files/Sublime Text 3/sublime_text.exe' -multiInst -nosession // your text editor  
```  
  
### GETTING A GIT REPOSITORY (do this EVERY time you're starting a NEW project)  
**19** in mingw64 type: ```cd /c/users/desktop/projects/testinggit``` (goto wherever is the path of your new projet like so: ```cd /path```)  
      it should display something like this:  
```
	Mladjone@Mladjone-PC MINGW64 ~/Desktop/Projects/TestingGit (thats how you know you're in a right directory)  
```
**20** in mingw64 type: ```git init``` (Initializing a Repository in an Existing Directory)  
      it should display something like this:  
```
	Initialized empty Git repository in C:/Users/Mladjone/Desktop/Projects/TestingGit/.git/  
```
      it also creates hidden folder ".git" inside your chosen destination folder.  
**21** for futher reference goto: https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository  
  
### INSTALATION OF PYTHON  
**01** goto: https://www.python.org/downloads/windows/  
**02** choose 2.7.x version of python, download and instal it  
  > ! IMPORTANT ! while following wizard instalation of python choose C:/phyton27 destination path and also the option "Add python.exe to Path"
  
**03** if needed path settins can be found on: http://stackoverflow.com/questions/3701646/how-to-add-to-the-pythonpath-in-windows-7  

### INSTALATION OF SASS  
**01** goto: http://rubyinstaller.org/downloads/  
**02** choose 2.2.x version of ruby, download and instal it  
  > ! IMPORTANT ! While following wizard instalation of ruby CHOOSE option "Add Ruby executables to your PATH"
  
**03** in terminal type: ```gem install sass```  
      it should display:  
```
	Successfully installed sass-3.4.22  
	Parsing documentation for sass-3.4.22  
	Installing ri documentation for sass-3.4.22  
	Done installing documentation for sass after 15 seconds  
	1 gem installed  
```
**04** in terminal type: ```sass -v``` (double checking if sass is instaled)  
      it should display:  
```
	Sass 3.4.22 (Selective Steve)  
```  
  
### scss TO css (do this EVERY time you're starting a NEW project)  
**05** in your project folder create new folder with name "scss"  
**06** inside of "scss" folder create as many .scss files you like  
```
      etc:  
	_base.scss  
	_mixins.scss  
	_variables.scss  
	_footer.scss  
	_header.scss  
	_nav.scss  
	main.scss  
```
**07** don't forget to import your .scss files into main.scss file  
      like so:  
```
	@import '_base.scss';  
	@import '_mixins.scss';  
	...  
```
**08** in terminal type: cd /c/users/desktop/projects/testinggit (goto wherever is the path of your new projet like so: cd /path)  
**09** in terminal type: ```sass --watch scss/main.scss:css/main.css``` (keeping track of your .scss files and converting them in .css automaticly)  
      it should display:  
```
	>>> Sass is watching for changes. Press Ctrl-C to stop.  
      	write css/main.css  
      	write css/main.css.map  
```  
    >  explanation of --watch command:  
	sass --watch input:output e.i. sass --watch input_folder_name/input_file_name.scss : output_folder_name/output_file_name.css  
#### OPTIONAL: syntax highlighting and tab/code completion for Sass and SCSS files (for sublime text 3 editor)  
     >  note: If your .scss files are presenting as text files with no auto completion folow the steps from 10-16/a OR set it to act as .css files by using ONLY step 16/b  
**10** goto: https://packagecontrol.io/installation  
**11** follow the instruction on the page for instalation of Package Control  
**12** restart Sublime Text 3  
**13** in sublime press: ```ctrl+shift+p``` (activating Command Palette)  
**14** in command palette type: ```Package Control: Install Package```  
**15** search for ```“Sass”``` and press Enter  
**16** /a. in sublime goto: ```view > sintax > open all with current extencion as...``` /choose SASS/  
**16** /b. in sublime goto: ```view > sintax > open all with current extencion as...``` /choose CSS/  
  
### INSTALATION OF GULP  
**01** in terminal type: ```npm rm --global gulp``` (checking if you have previously installed a version of gulp globally to make sure your old version doesn't collide with gulp-cli)  
**02** in terminal type: ```npm install --global gulp-cli``` (instalation of gulp-cli)  
      it should display:  
```
	C:\Users\Your_User_Name\AppData\Roaming\npm\gulp -> C:\Users\Your_User_Name\AppData\Roaming\npm\node_modules\gulp-cli\bin\gulp.js  
	C:\Users\Your_User_Name\AppData\Roaming\npm  
	`-- gulp-cli@1.2.1  
  	+-- archy@1.0.0  
	...  
```
**03** in terminal type: ```gulp -v``` (checking if corect version of gulp is instaled)  
      it should display:  
```
	CLI version 1.2.1  
```  
  
### GULP SETUP (do this EVERY time you're starting a NEW project)  
**04** Create a ```gulpfile.js``` at the root of your project:  
      inside of gulpfile.js writte:  
```
	var gulp = require('gulp');  
	gulp.task('default');  
```  
      save file.  
**05** in terminal type: ```gulp```  
      it should display:  
```
	Using gulpfile ~\Desktop\Projects\TestingGit\gulpfile.js  
	Starting 'default'...  
	Finished 'default' after 99 ms  
```
**06** in terminal type: ```npm i -D gulp-sass```  
      it should display:  
```
	...some very long message...  
```
**07** edit ```gulpfile.js``` with:  
```
	var gulp = require('gulp');  
	var sass = require('gulp-sass');  
	gulp.task('sass', function(){  
	  return gulp.src('.sass/**/*.scss')  
	  .pipe(sass().on('error', sass.logError))  
	  .pipe(gulp.dest('./css'))  
	});  
	gulp.task('sass:watch', function(){  
	  gulp.watch('./sass/**/*.scss', ['sass'])  
	});  
```
**08** in terminal type: ```gulp sass:watch```  
      it should display:  
```
	Using gulpfile ~\Desktop\Projects\TestingGit\gulpfile.js  
	Starting 'sass:watch'...  
	Finished 'sass:watch' after 13 ms  
```
**09** to stop watching sass files, in terminal press ```ctrl+c```  
  
# GO GO WEB STARTIT KIT
**01** in terminal goto: destination folder where you're starting a new project  
**02** in terminal type: ```git clone https://github.com/daliborgogic/web-startit-kit.git```  
**03** in terminal go to project folder  
**04** in terminal type: ```nmp i```  
      it should display:  
```
	...some realy long message...  
```  
  if displaying an error:  
```  
" Failed at the sharp@0.15.1 install script 'node-gyp rebuild'. " (usualy common for windows users), follow steps 5-FINAL STEP, otherwise goto FINAL STEP.  
```    
**05** Fixing error:  
**06** goto: https://www.visualstudio.com/downloads/download-visual-studio-vs#d-build-tools  
**07** click: Download (downloading Microsoft Build Tools 2015 Update 3)  
**08** instal previously downloaded file  
  > note: if .net Framework is required to instal Microsoft Build Tools, go to microsoft site and instal it
  
**09** restart PC  
**10** in sublime goto: ```Preferences > Settings - User```  
**11** write: ```"atomic_save": true```  
**12** in terminal go to project folder  
**13** in terminal type: ```npm i --msvs_version=2015```  
**FINAL STEP** in terminal type: ```gulp```  
  > to stop watching sass files, in terminal press ```ctrl+c```  