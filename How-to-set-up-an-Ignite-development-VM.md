How to set up an Ignite development VM
======================================

 1. Make sure Vagrant is installed on the host machine, as detailed in the
    [getting started guide][vagrant-gs].

 2. In your project directory, run:
    
        git clone git@github.com:mozilla/playdoh.git
        git clone git@github.com:rossbruniges/mozilla-ignite.git
        ln -s mozilla-ignite playdoh/

 3. Run `vagrant up`, but hit `Ctrl-C` twice as soon as 'VM booted and ready for
    use' shows up. Then run `vagrant halt` to shut down the VM. Open up
    VirtualBox, find the VM you just created, find the SATA controller in the
    storage settings and tick the "Use host I/O cache" checkbox. Then return to
    the command prompt and run `vagrant up`. This should take about 10 minutes.
    
    This workaround is due to a [problem][iocache] with ext4 filesystems
    on Vagrant boxes under Mac OS X.

 4. In the `Vagrantfile` file, find the line:
    
        config.vm.share_folder("v-root", MOUNT_POINT, ".")
    
    And add after it:
    
        config.vm.share_folder("ignite", "/home/vagrant/mozilla-ignite", "mozilla-ignite")
    
    You can do the same for the NFS section too, if you want to use NFS. Your
    mileage may vary.

 5. Run `vagrant reload` to load the new shared folder configuration.
 6. Run `vagrant ssh` to connect to the guest machine
 7. To install the necessary packages, run:
    
        sudo apt-get install python-virtualenv git-core
        virtualenv mozilla-ignite-env
        source mozilla-ignite-env/bin/activate
    
 8. From this point, you should be able to follow the [project README][readme]
    to set up the requirements and the database connection.

 9. Run the development server with:
    
        DJANGO_SITE=ignite ./manage.py runserver 0.0.0.0:8000
    
    The explicit bind address is necessary to allow the host to connect over
    the forwarded port.

 10. Point your browser to `http://localhost:8000/admin/` and create the
     necessary Project and Challenge entities: look in `settings_ignite.py` for
     their respective slugs.

[vagrant-gs]: http://vagrantup.com/docs/getting-started/index.html
[iocache]: http://joeshaw.org/2011/09/30/terrible-vagrant-virtualbox-performance-on-mac-os-x/
[readme]: https://github.com/rossbruniges/mozilla-ignite/blob/dev/README.md