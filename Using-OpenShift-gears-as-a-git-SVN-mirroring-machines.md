Summary instructions
====================

This tutorial provides a summary list of instructions on how to use the scripts for this project  [Unofficial-Extend-Project-Mirror](https://github.com/Unofficial-Extend-Project-Mirror/scripts) on [OpenShift](https://www.openshift.com/)'s gears.

**Warning**: There instructions were created for OpenShift v2, which ended on the 30th of September 2017. Upgrading to OpenShift v3 proved to be fairly cumbersome, mostly because:

    * they only provide 1GB for the free account;
    * it's fairly more complex to set things up;
    * it's not possible to run cron jobs, according to the description.

Therefore, these instructions are left here as a future reference. This mirroring strategy will be revised soon and rely instead on some sort of VPS service...


Requirements
============

For better or for worse, OpenShift v2 does not provide Git+SVN support on their online servers, which we need for this project; they only support Git. Therefore, we need to upload our own binaries to get things going. Fortunately, they're using RHEL 6.5 (at least at the time of this writing), which means that we can rely on CentOS 6.5 to get the packages we need.

References:
  * http://stackoverflow.com/a/9321723
  * http://my.itwnik.com/2012/05/simple-chroot-environment-on-centosrhel-with-yum/
  * http://www.cyberciti.biz/faq/yum-downloadonly-plugin/

The following steps assume you have CentOS 6.5 in hand, either in a real or virtual machine:

  1. Create a local jail root (also as _root_) in `/opt/chroot` that will have a local installation of the files we need:
    ```
    rpm -i --root=/opt/chroot --nodeps http://mirror.centos.org/centos/6/os/x86_64/Packages/centos-release-6-5.el6.centos.11.1.x86_64.rpm
    ```

  2. Install the base packages that OpenShift v2 probably has got installed on their servers:
    ```
    yum --installroot=/opt/chroot install -y yum
    yum --installroot=/opt/chroot groupinstall "Web Server"
    ```

  3. Download in a _sneaky way_ the packages we'll need to upload to the online machines:
    ```
    yum --installroot=/opt/chroot install git svn git-svn --downloadonly  --downloaddir=/opt/gitsvn
    ```

      * This relies on already having installed the `yum` plug-in `downloadonly`:
        ```
        yum install yum-downloadonly
        ```

  4. Once everything is downloaded, unpack the downloaded RPM files:
    ```
    cd /opt/gitsvn
    for a in *.rpm; do rpm2cpio $a | cpio -idmv; done
    ```

  5. Finally, get rid of the RPM files, replace hardlinks with softlinks and package the contents of the current folder:
    ```
    rm *.rpm
    find usr/libexec/git-core/ -samefile usr/libexec/git-core/git | \
        grep -ve "git$" | while read line
        do
            rm $line
            ln -s git $line
        done
    tar -cjf gitsvn2.tar.bz2 *
    ```

      * The choice of the name `gitsvn2.tar.bz2` is simply because it's what I used. Keep this file handy for when you want to upload it to the machines on OpenShift v2.



On OpenShift v2
===============

Steps:

  1. Create your own account at [OpenShift](https://www.openshift.com/) (**see warning at the top of this page**).

      * Note: You get 3 gears for free and 2 will be needed for maintaining all of the current mirrored repositories.

  2. Get the RedHat OpenShift tools onto your Linux box. I used Ubuntu, so the commands were as follows:
    ```
    sudo apt-get install ruby-full rubygems git-core
    sudo gem install rhc
    ```

      * For later updating:
        ```
        sudo gem update rhc
        ```

  3. Prepare your Linux box for handling your OpenShift account:
    ```
    rhc setup
    ```

  4. Now you can create the two machines/gears needed for keeping the mirrored repositories up-to-date:
    ```
    rhc create-app unofficialextendmirror python-2.6
    rhc create-app unofficialextendmirror2 python-2.6
    ```

      * For each created machine, you should get something like this:
        ```
              Your application 'unofficialextendmirror' is now available.

                URL:        http://unofficialextendmirror-yourusername.rhcloud.com/
                SSH to:     112233445566778899aabbccdd@unofficialextendmirror-yourusername.rhcloud.com
                Git remote: ssh://112233445566778899aabbccdd@unofficialextendmirror-yourusername.rhcloud.com/~/git/unofficialextendmirror.git/
                Cloned to:  /home/yourusername/OpenShift/unofficialextendmirror

              Run 'rhc show-app unofficialextendmirror' for more details about your app.
        ```
      So it's advisable to write down this somewhere, for both machines.

  5. Add the `cron` cartridge to both machines:
    ```
    rhc add-cartridge cron-1.4 --app unofficialextendmirror
    rhc add-cartridge cron-1.4 --app unofficialextendmirror2
    ```

      * It should give you an output similar to this:
        ```
        To schedule your scripts to run on a periodic basis, add the scripts to 
        your application's .openshift/cron/{minutely,hourly,daily,weekly,monthly}/
        directories (and commit and redeploy your application).
        Example: A script .openshift/cron/hourly/crony added to your application
                 will be executed once every hour.
                 Similarly, a script .openshift/cron/weekly/chronograph added
                 to your application will be executed once every week.
        Starting CRON cart

        You can manage the cartridge by running one of these commands

        rhc cartridge start -a unofficialextendmirror -c cron-1.4
        rhc cartridge stop -a unofficialextendmirror -c cron-1.4
        rhc cartridge restart -a unofficialextendmirror -c cron-1.4
        rhc cartridge reload -a unofficialextendmirror -c cron-1.4
        rhc cartridge status -a unofficialextendmirror -c cron-1.4
        ```

  6. Remember the resulting file from the [Requirements](Using-OpenShift-gears-as-a-git-SVN-mirroring-machines#requirements) section? Namely `gitsvn2.tar.bz2`? You're going to have to upload it to the remote machine, something like this:
    ```
    scp gitsvn2.tar.bz2 112233445566778899aabbccdd@unofficialextendmirror-yourusername.rhcloud.com:~/app-root/data/ 
    ```

      * The SSH address `112233445566778899aabbccdd@unofficialextendmirror-yourusername.rhcloud.com` is from that block of information given when the machines/gears were created.
      * Keep in mind to do this upload for both machines!

  7. Now log-in to each one of the machines, e.g.:
    ```
    ssh 112233445566778899aabbccdd@unofficialextendmirror-yourusername.rhcloud.com
    ```

  8. Now run the following commands, which will set-up everything needed for the base infrastructure:
    ```
    #go into the "~/app-root/data/" folder
    cd $OPENSHIFT_DATA_DIR

    #Unpack the package you got from CentOS 6.4
    mkdir gitsvn2
    cd gitsvn2
    tar -xf ../gitsvn2.tar.bz2
    cd ..

    #Create SSH access for GitHub, along with a key that you will need later on
    mkdir .ssh
    ssh-keyscan -H github.com > .ssh/known_hosts
    for a in $(seq 128 131); do   ssh-keyscan -H 192.30.252.$a >> .ssh/known_hosts ; done
    ssh-keyscan -H 204.232.175.90 >> .ssh/known_hosts
    ssh-keygen -t rsa -N "" -f ${OPENSHIFT_DATA_DIR}.ssh/id_rsa

    #Create the ".bash_profile" file that will be necessary for getting the shell using your package
    echo 'alias ll="ls -l"' >> .bash_profile
    echo 'export PERL5LIB=${OPENSHIFT_DATA_DIR}gitsvn2/usr/lib64/perl5/:${OPENSHIFT_DATA_DIR}gitsvn2/usr/lib64/perl5/vendor_perl:${OPENSHIFT_DATA_DIR}gitsvn2/usr/share/perl5/:${OPENSHIFT_DATA_DIR}gitsvn2/usr/share/perl5/vendor_perl/' >> .bash_profile
    echo 'export PATH=$PATH:${OPENSHIFT_DATA_DIR}gitsvn2/usr/bin:${OPENSHIFT_DATA_DIR}gitsvn2/usr/libexec/git-core/' >> .bash_profile
    echo 'export LD_LIBRARY_PATH=${OPENSHIFT_DATA_DIR}gitsvn2/usr/lib64/:$LD_LIBRARY_PATH' >> .bash_profile
    echo 'export GIT_SSH="${OPENSHIFT_DATA_DIR}/myssh"' >> .bash_profile

    #source the file ".bash_profile"
    . .bash_profile
    ```

  7. Now, run the following command, to see the ssh key that was created for using in GitHub:
    ```
    cat ${OPENSHIFT_DATA_DIR}.ssh/id_rsa.pub
    ```

      * Add this key to your GitHub account, as explained here: [Step 3: Add your SSH key to GitHub](https://help.github.com/articles/generating-ssh-keys#step-3-add-your-ssh-key-to-github)

  8. Now get the scripts that will assist you in maintaining the mirroring _on schedule_ (continue running these commands from where you left off in step #6):
    ```
    git clone https://github.com/Unofficial-Extend-Project-Mirror/scripts.git
    mv scripts/* scripts/.git* ./
    rmdir scripts
    git config user.name "unofficialextendmirror"
    git config user.email "unofficialextendmirror@github"
    git remote rm origin
    git remote add origin git@github.com:Unofficial-Extend-Project-Mirror/scripts.git
    git branch --set-upstream-to=origin/master master
    ```

  9. The following step depends if you want to perform these steps online (which will not be permanent) or by using the OpenShift Git SSH (which will be permanent):

      a. Done directly online:
        ```
        cp pullPush ../repo/.openshift/cron/hourly/

        #for restarting cron and getting it to use the scripts ASAP
        ctl_app restart --cart=cron-1.4
        ```

      b. Done on your local machine and later pushed to the OpenShift accounts:
        ```
        # This is a fictitious path, where you have both gears/machines cloned into:
        cd ~/OpenShift

        # Clone the scripts repository as well
        git clone https://github.com/Unofficial-Extend-Project-Mirror/scripts.git

        # for each machine, copy the scripts and 
        for machineRepo in unofficialextendmirror unofficialextendmirror2; do
          cp scripts/pullPush $machineRepo/.openshift/cron/hourly/
          cd $machineRepo
          git add .openshift/cron/hourly/* .openshift/cron/daily/*
          git commit -m "Added the scripts that keep things running."
          git push
          cd ..
        done
        ```

  10. Back on the online machines, continue from the location at step #6 and run:
    ```
    echo "RewriteEngine On
    RewriteCond %{HTTP_HOST} ^unofficialextendmirror-wyldckat.rhcloud.com$
    RewriteRule ^application/(.*)$ http://unofficial-extend-project-mirror.github.io [R=301,L]" > \
          ../repo/wsgi/.htaccess

    ctl_app restart --cart=python-2.6
    ```

      * This will make sure that the online site will redirect to the main project website, to avoid overloading even more those machines...

  11. Now comes the time to create the mirrors of the Git and SVN sites, which is discussed in the next section [Creating the mirrors](Using-OpenShift-gears-as-a-git-SVN-mirroring-machines#creating-the-mirrors).

  12. Another advantage to using the Python cartridge is that we can install whichever Python packages we may need. In this case, mirroring Mercurial repositories to git repositories, means that we need to install `mercurial`. To do, including using [git-remote-hg](https://github.com/felipec/git-remote-hg), simply do these steps:
    ```
    cd ${OPENSHIFT_DATA_DIR}gitsvn2/usr/bin
    easy_install mercurial
    wget https://raw.github.com/felipec/git-remote-hg/master/git-remote-hg -O git-remote-hg
    chmod +x git-remote-hg
    ```




Creating the mirrors
====================
There are two ways of doing this:

  1. [Locally then upload](Using-OpenShift-gears-as-a-git-SVN-mirroring-machines#locally-then-upload) - You can create the mirrors locally on your machine and then push the clean repositories to the online machines. This was the method that was initially used and it was _very slow_.

  2. [Directly online](Using-OpenShift-gears-as-a-git-SVN-mirroring-machines#directly-online) - You can create the mirrors directly online, which is written here, but untested.


Locally then upload
-------------------
Steps:

  1. From inside the folder where you have the local clone of the `scripts` repository (step 9.b from section [On OpenShift](Using-OpenShift-gears-as-a-git-SVN-mirroring-machines#on-openshift)), run all of the commands from the file [Extend-clonings.txt](https://raw.github.com/Unofficial-Extend-Project-Mirror/scripts/master/Extend-clonings.txt); and also run the script `pullAllRepos.sh`, for making sure everything is well packed before uploading, as well as `associateReposToGithub.sh` for associating to the mirror project. For example:
    ```
    cd ~/OpenShift/scripts
    bash Extend-clonings.txt
    ./pullAllRepos.sh
    ./associateReposToGithub.sh
    ```

  2. Once the local mirrors are complete and the repositories are assigned to each machine folder (see the last lines of the file [Extend-clonings.txt](https://raw.github.com/Unofficial-Extend-Project-Mirror/scripts/master/Extend-clonings.txt)), upload the repositories by running:
    ```
    #upload the files for the first machine
    cd machine1
    for a in *; do
      rsync -av -e ssh --copy-unsafe-links --progress $a \
      112233445566778899aabbccdd@unofficialextendmirror-yourusername.rhcloud.com:~/app-root/data/
    done
    cd ..

    #upload the files for the second machine
    cd machine2
    for a in *; do
      rsync -av -e ssh --copy-unsafe-links --progress $a \
      112233445566778899aabbccdd@unofficialextendmirror2-yourusername.rhcloud.com:~/app-root/data/
    done
    cd ..
    ```

  3. And it's complete! Although it will probably take a _loooooooooooong_ while to upload everything...


Directly online
---------------

As indicated above, this has not yet been fully tested, but it should work.

  1. Log in to the first machine:
    ```
    ssh 112233445566778899aabbccdd@unofficialextendmirror-yourusername.rhcloud.com
    ```

  2. Go into the `data` folder and clone the repositories for the first machine:
    ```
    cd $OPENSHIFT_DATA_DIR

    #source the file ".bash_profile"
    . .bash_profile

    #Clone them all
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Core/OpenFOAM-1.5-dev/ openfoam-extend-Core-OpenFOAM-1.5-dev
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder/other/scripting/PyFoam/ openfoam-extend-Breeder-other-scripting-PyFoam
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.5/OSIG/Turbulence openfoam-extend-Breeder1.5-OSIG-Turbulence
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.5/other/testHarness/ openfoam-extend-Breeder1.5-other-testHarness
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.5/libraries/alternateChemistryModels/ openfoam-extend-Breeder1.5-libraries-alternateChemistryModels
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.5/libraries/canteraThermosChemistry/ openfoam-extend-Breeder1.5-libraries-canteraThermosChemistry
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.5/libraries/equationReaderExtension/ openfoam-extend-Breeder1.5-libraries-equationReaderExtension
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.5/libraries/multiSolverExtension/ openfoam-extend-Breeder1.5-libraries-multiSolverExtension

    #better make sure to do some garbage collection
    ./specialGarbageCollection.sh

    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.5/solvers/AlternateChemistry/ openfoam-extend-Breeder1.5-solvers-AlternateChemistry
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.5/solvers/other/solidParticleFoam/ openfoam-extend-Breeder1.5-solvers-other-solidParticleFoam
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.5/solvers/other/IcoLagrangianFoam/ openfoam-extend-Breeder1.5-solvers-other-IcoLagrangianFoam
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.5/solvers/other/IcoStructFoam/ openfoam-extend-Breeder1.5-solvers-other-IcoStructFoam
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.5/utilities/parallelProcessing/WriteDecomposition/ openfoam-extend-Breeder1.5-utilities-parallelProcessing-WriteDecomposition

    #better make sure to do some garbage collection
    ./specialGarbageCollection.sh

    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.5/utilities/mesh/manipulation/MakeAxialMesh/ openfoam-extend-Breeder1.5-utilities-mesh-manipulation-MakeAxialMesh
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.5/utilities/preProcessing/simpleViewer_1.6/ openfoam-extend-Breeder1.5-utilities-preProcessing-simpleViewer_1.6
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.5/utilities/preProcessing/simpleViewer/ openfoam-extend-Breeder1.5-utilities-preProcessing-simpleViewer
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.6/OSIG/Turbulence/ openfoam-extend-Breeder1.6-OSIG-Turbulence
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.6/OSIG/TurboMachinery/ openfoam-extend-Breeder1.6-OSIG-TurboMachinery
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.6/libraries/IOReferencerObject/ openfoam-extend-Breeder1.6-libraries-IOReferencerObject
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.6/libraries/equationReaderExtension/ openfoam-extend-Breeder1.6-libraries-equationReaderExtension
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.6/other/patchMacOSX/ openfoam-extend-Breeder1.6-other-patchMacOSX

    #better make sure to do some garbage collection
    ./specialGarbageCollection.sh

    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.6/other/waves2Foam/ openfoam-extend-Breeder1.6-other-waves2Foam
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.6/shipHydrodynamicIG/ openfoam-extend-Breeder1.6-shipHydrodynamicIG
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.6/utilities/mesh/manipulation/MakeAxialMesh/ openfoam-extend-Breeder1.6-utilities-mesh-manipulation-MakeAxialMesh
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.7/libraries/swak4Foam/ openfoam-extend-Breeder1.7-libraries-swak4Foam
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_2.0/OSIG/TurboMachinery/ openfoam-extend-Breeder2.0-OSIG-TurboMachinery
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_2.0/libraries/swak4Foam/ openfoam-extend-Breeder2.0-libraries-swak4Foam
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_2.0/solvers/other/solidParticleFoam/ openfoam-extend-Breeder2.0-solvers-other-solidParticleFoam
    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_2.0/utilities/mesh/manipulation/MakeAxialMesh/ openfoam-extend-Breeder2.0-utilities-mesh-manipulation-MakeAxialMesh

    #better make sure to do some garbage collection
    ./specialGarbageCollection.sh

    #Associate the repositories to the project at Github
    ./associateReposToGithub.sh
    ```

  3. Log in from the first machine and log in to the second one:
    ```
    exit
    ssh 112233445566778899aabbccdd@unofficialextendmirror2-yourusername.rhcloud.com
    ```

  4. Go into the `data` folder and clone the repositories for the second machine:
    ```
    cd $OPENSHIFT_DATA_DIR

    #source the file ".bash_profile"
    . .bash_profile

    git svn clone svn://svn.code.sf.net/p/openfoam-extend/svn/trunk/Breeder_1.5/OSIG/TurboMachinery openfoam-extend-Breeder1.5-OSIG-TurboMachinery

    #better make sure to do some garbage collection
    ./specialGarbageCollection.sh

    #Clone the git repositories
    git clone --mirror git://git.code.sf.net/p/openfoam-extend/DensityBasedTurbo openfoam-extend-DensityBasedTurbo.git
    git clone --mirror git://git.code.sf.net/p/openfoam-extend/OpenFOAM-1.6-ext openfoam-extend-OpenFOAM-1.6-ext.git
    git clone --mirror git://git.code.sf.net/p/openfoam-extend/ShipHydroSIG openfoam-extend-ShipHydroSIG.git
    git clone --mirror git://git.code.sf.net/p/openfoam-extend/UsbStickCreation openfoam-extend-UsbStickCreation.git

    #Associate the repositories to the project at Github
    ./associateReposToGithub.sh
    ```

  5. Exit the second machine and it's all ready to go!


Monitoring mirroring status
===========================
The following examples are the links for the respective log list and RSS feed with links to said log files:
  * http://unofficialextendmirror-yourusername.rhcloud.com/static/logs.html
  * http://unofficialextendmirror-yourusername.rhcloud.com/static/rss.xml
  * http://unofficialextendmirror2-yourusername.rhcloud.com/static/logs.html
  * http://unofficialextendmirror2-yourusername.rhcloud.com/static/rss.xml

During a day, the repositories will be updated once every 2-3 hours. The full output of the updates will be placed in the log file for the day. Once the day is over, the old log is compressed with `gzip` to save space and the respective link is updated.

If you do not have a Bronze account in OpenShift, you'll need to monitor the RSS feeds once every 24h to maintain the VM up and running.
