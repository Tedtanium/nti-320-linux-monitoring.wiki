
**Installation stuff.**

yum install rpm-build make gcc git -y


**Creates directory for RPM.**

mkdir -p /root/rpmbuild/{BUILD,RPMS,SOURCES,SPECS,SRPMS}


yum install -y wget

**Pulls down the tarball for the package. Place it in the SOURCES directory. When automating, use wget -P <directory>.**

wget <helloworld-0.1.tar.gz (link to raw)>



**Pull down or make a shell file.**
wget <helloworld.sh (link to raw)>



**Pull down hello.spec. Put it in the SPECS directory.**

wget <hello.spec (link to raw)>



**Creates an RPM file out of the specs?**

rpmbuild -v -bb --clean SPECS/hello.specs



**Change to RPMS directory before doing this.**

yum install helloworld-0.1-1.e17.centos.x86_64.rpm

