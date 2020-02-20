# Installing the CORE PoC application locally for development

We recommend using Vagrant and Homestead. It is also possible to install all dependencies locally. If that's the case with you these instructions will still apply but you'll be running all commands in the same environment instead of performing certain commands within the Homestead VM.

> All instructions were written for a Windows environment in mind, alter commands to fit your environment

## Setting up Homestead

Laravel has written a great guide to setup Homestead on your machine, so head over to [the Laravel Documentation](https://laravel.com/docs/6.x/homestead) and follow the instructions you'll find there.

### TLDR version

- Install [VirtualBox](https://www.virtualbox.org)
- Install [Vagrant](https://www.vagrantup.com/downloads.html)
- Install [NPM](https://www.npmjs.com/get-npm)
- Run ```vagrant box add laravel/homestead```
- ```git clone https://github.com/laravel/homestead.git ~/Homestead```
- ```cd ~/Homestead```
- ```git checkout release```
- ```bash init.sh``` on osx/linux OR ```init.bat``` on windows

### Configuring homestead

1. Open up your ```Homestead.yaml``` file
2. You want to map the ```/home/vagrant/websites``` directory to your local directory which contains the CORE PoC application. In my case that's ```D:\Code\Websites```, so my ```folders``` entry in the ```Homestead.yaml``` file looks like this:

```
folders:
    - map: D:\Code\Websites
      to: /home/vagrant/websites
```

3. Next, you want to map the specific CORE PoC website to the domain we'll be using for viewing/testing the application. In my case:

```
sites:
    - map: core.test
      to: /home/vagrant/websites/CORE-PoC/public
```

4. Next, we want to set up a database so homestead will automatically create it for us:

```
databases:
    - core
```

5. Save and close the ```Homestead.yaml``` file
6. Open up your ```hosts``` file. On windows it's located at ```C:\Windows\System32\drivers\etc``` and on Linux, it's ```/etc/hosts```.
7. Add the following entry (or adjust it to whatever you've chosen in the previous steps):

```
192.168.10.10		core.test
```

8. That's it. Now it's time to start up homestead. Make sure your command prompt has admin privileges or you'll have trouble symlinking on Windows later on.

```
cd ~/Homestead
vagrant up (_On Windows run Command prompt or Powershell as Administrator._) 
```

9. You can SSH into your machine by running ```vagrant ssh```

10. Run ```exit``` from within the machine to exit like you normally would

11. Every time you update the Homestead.yaml file, you'll have to "provision" it. Vagrant will reboot and read your new configuration entries and apply them accordingly. To do this you'll have the following command:

```vagrant provision``` or ```vagrant reload```

12. To suspend the vm you run ```vagrant suspend```

### Theory

Now that we've setup homestead it's important to understand what's going on while developing a Laravel application.

1. The codebase is located on your local system, which is synced to your VM as you update it. 
2. The VM is running the server which is serving your application and is interpreting your code.
3. The frontend assets are compiled on your local system and the compiled assets are synced to the VM.

So with this is mind; you need to make sure you run all ```composer``` and ```php artisan``` commands in your VM and not on your local environment. All ```npm``` commands, on the other hand, do need to run on your local system.

### Setting up the CORE application

0. ```cd D:/Code/Websites``` *(Change to wherever you're storing the code)*
1. ```git clone --recurse-submodules https://github.com/tessify-org/CORE-PoC.git CORE-PoC```
2. SSH into your vagrant instance with an administrator privileged command prompt using the following command: ```vagrant up && vagrant ssh```

3. ```cd websites/CORE-PoC```
4. ```composer install```
5. ```cp .env.example .env```
6. ```nano .env``` and set the following values:
```
APP_NAME=CORE
APP_URL=http://core.test
DB_DATABASE=core
DB_USERNAME=homestead
DB_PASSWORD=secret
```
7. ```cd websites/CORE-PoC```
8. ```php artisan migrate```
9. ```php artisan db:seed```
10. ```php artisan key:generate```
11. ```php artisan storage:link```

Now in your local environment (and not your vagrant machine) run the following commands to build the frontend assets and setup live reloading:

12. ```npm install```
13. Check your ```webpack.mix.js``` file and make sure it reflects the configuration settings you've set in your ```.env file```
14. ```npm run watch``` *(you'll have to run this twice the first time)*

Done! The core website should now be running on core.test and a live-reload version should be available on http://localhost:3000 or whatever port you're proxying on (set this in webpack.mix.js).

### Setting up the CORE queue workers

See [the Queues & Supervisor page](https://github.com/tessify-org/CORE/wiki/Queues-&-Supervisor) of the wiki for further instructions on how to make queues work.