## Install instructions  

First and foremost you need to have a way to clone the project. After you successfully cloned it you are ready to proceed (for more info on git repositories click [here](https://help.github.com/articles/set-up-git/) ).  

The website runs under Apache server running PHP. MySql required.  
The most easiest way to install is to get the [XAMPP package](https://www.apachefriends.org/download.html) for PHP 7.1.1 and follow the instructions:  

![Xampp webpage](http://imgur.com/668r5Oj.jpg)  
-------------------
![XAMPP install](http://imgur.com/queVugK.jpg)  
-------------------
After the installation is completed you must enter the Apache config files by clicking as shown below:  
  

![Xampp config click](http://imgur.com/D0Sqqi6.jpg)  
------------------
and change the "Listen" propriety to 3000 in httpd.conf and 3001 in httpd-ssl.conf: 
  
 
![listen](http://imgur.com/ktdmvWj.jpg)  
----------
Next replace /xampp/htdocs to the location of the project:  
  

![htdocs to git cloned](http://imgur.com/1AJ5niC.jpg)  
------------------------
Now for the database: you need to import the structure and basic data inside the sql database. For this we will use the phpmyadmin control panel embedded inside the website - in eg. localhost:3000/phpmyadmin (more information [here](https://phpmyadmin-english-united-kingdom.readthedocs.io/en/latest/) ). First a database must be created named "altf4maindatabase" (leave the settings at default):  
  

![db creation](http://imgur.com/Lz9ART8.jpg)  
-----------------------
After you create it, select it by clicking on it in the left panel and select the import tab. Here select the file "/sql/altf4maindatabase.sql" contained within the project:  
  

![import db](http://imgur.com/hTiRXZW.jpg)  
----------------------
You're all done. Now all the pages should work properly. If any error occurs please leave an issue note containing a screenshot of the website or what i missed from this tutorial.