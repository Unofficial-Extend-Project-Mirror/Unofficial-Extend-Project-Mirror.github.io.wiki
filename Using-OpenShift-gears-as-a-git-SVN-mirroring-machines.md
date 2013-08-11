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

  6. Remember...