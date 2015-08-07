# How to Configure your Development Environment for SafeAssist

SafeAssist is built on top of the Laravel PHP MVC framework. 

## Download Necessary Tools

SafeAssist is developed through an instance of the[Laravel Homestead virtual machine](http://laravel.com/docs/5.1/homestead), so your first step will be to get an instance of this VM running. Visit the link above and follow the instructions up to the point which reads "Cloning the Homestead Repository".

## Clone SafeAssist

Next, clone the safe assist repository using either a [GUI client](https://git-scm.com/downloads) or the command-line client.

## Configure Homestead

Continue following the homestead installation instructions up to the "configuring shared folders" section. Make sure that under "folders" the "laravel-src" folder from your Safe-Assist clone is linked to /home/vagrant/safeassist. Also Make sure safeassist.app is linked to /home/vagrant/safeassist/public under "sites". Finally, list "safeassist" under databases. 

As an example, here is my Homestead.yaml file:

    ---
    ip: "192.168.10.10"
    memory: 2048
    cpus: 1
    provider: virtualbox
    
    authorize: ~/.ssh/id_rsa.pub
    
    keys:
        - ~/.ssh/id_rsa
    
    folders:
        - map: /home/joey/git/Safe-Assist/laravel-src
          to: /home/vagrant/safeassist
    
    sites:
        - map: safeassist.app
          to: /home/vagrant/safeassist/public
    
    databases:
        - safeassist
    
    variables:
        - key: APP_ENV
          value: local

Finish the configuration instructions by updating your hosts file (using safeassist.app instead of homestead.app).
