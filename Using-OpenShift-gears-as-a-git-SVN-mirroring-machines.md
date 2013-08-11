Summary instructions
====================

This tutorial provides a summary list of instructions on how to use the scripts for this project  [Unofficial-Extend-Project-Mirror](https://github.com/Unofficial-Extend-Project-Mirror/scripts) on [OpenShift](https://www.openshift.com/)'s gears.

Requirements
============

For better or for worse, OpenShift does not provide Git+SVN support on their online servers, which we need for this project; they only support Git. Therefore, we need to upload our own binaries to get things going. Fortunately, they're using RHEL 6.4 (at least at the time of this writing), which means that we can rely on CentOS 6.4 to get the packages we need.

References:
  * http://stackoverflow.com/a/9321723
  * http://my.itwnik.com/2012/05/simple-chroot-environment-on-centosrhel-with-yum/
  * http://www.cyberciti.biz/faq/yum-downloadonly-plugin/

The following steps assume you have CentOS 6.4 in hand, either in a real or virtual machine:

  1. Create a local jail root (also as _root_) in `/opt/chroot` that will have a local installation of the files we need:
```
rpm -i --root=/opt/chroot --nodeps http://mirror.centos.org/centos/6/os/x86_64/Packages/centos-release-6-4.el6.centos.10.x86_64.rpm
```

  2. Install the base packages that OpenShift probably has got installed on their servers:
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

  5. Finally, get rid of the RPM files and package the contents of the current folder:
```
rm *.rpm
tar -cjf gitsvn2.tar.bz2 *
```
    * The choice of the name `gitsvn2.tar.bz2` is simply because it's what I used. Keep this file handy for when you want to upload it to the machines on OpenShift.



On OpenShift
============

Steps:

  1. Create your own account at [OpenShift](https://www.openshift.com/).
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

  6. Remember the resulting file from the [Requirements](#Requirements) section? Namely `gitsvn2.tar.bz2`? You're going to have to upload it to the remote machine, something like this:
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
ssh-keyscan -H 204.232.175.90 >> .ssh/known_hosts
ssh-keygen -t rsa -N "" -f ${OPENSHIFT_DATA_DIR}.ssh/id_rsa

#Create the ".bash_profile" file that will be necessary for getting the shell using your package
echo 'alias ll="ls -l"' >> .bash_profile
echo 'export PERL5LIB=${OPENSHIFT_DATA_DIR}gitsvn2/usr/lib64/perl5/:${OPENSHIFT_DATA_DIR}gitsvn2/usr/lib64/perl5/vendor_perl:${OPENSHIFT_DATA_DIR}gitsvn2/usr/share/perl5/:${OPENSHIFT_DATA_DIR}gitsvn2/usr/share/perl5/vendor_perl/' >> .bash_profile
echo 'export PATH=${OPENSHIFT_DATA_DIR}gitsvn2/usr/bin:${OPENSHIFT_DATA_DIR}gitsvn2/usr/libexec/git-core/:$PATH' >> .bash_profile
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
    * Done directly online:
```
cp pullPush ../repo/.openshift/cron/hourly/
cp selfWakeUp ../repo/.openshift/cron/daily/

#for restarting cron and getting it to use the scripts ASAP
ctl_app restart --cart=cron-1.4
```
    * Done on your local machine and later pushed to the OpenShift accounts:
```
# This is a fictitious path, where you have both gears/machines cloned into:
cd ~/OpenShift

# Clone the scripts repository as well
git clone https://github.com/Unofficial-Extend-Project-Mirror/scripts.git

# for each machine, copy the scripts and 
for machineRepo in unofficialextendmirror unofficialextendmirror2; do
  cp scripts/pullPush $machineRepo/.openshift/cron/hourly/
  cp scripts/selfWakeUp $machineRepo/.openshift/cron/daily/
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

  11. Now comes the time to create the mirrors of the Git and SVN sites, which is discussed in the next section [Creating the mirrors](#Creating the mirrors).


Creating the mirrors
====================