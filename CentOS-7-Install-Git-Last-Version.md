CentOS-7 does includes an old version of git, let's update!

### To remove old version

* sudo yum remove git*

### To install recent version:

* sudo yum -y install  https://centos7.iuscommunity.org/ius-release.rpm
* sudo yum -y install  git2u-all
* git --version


### To install latest from sources:

* sudo yum groupinstall "Development Tools"
* sudo yum -y install wget perl-CPAN gettext-devel perl-devel  openssl-devel  zlib-devel
* wget https://github.com/git/git/archive/v2.26.2.tar.gz
* tar -xvf v2.26.2.tar.gz
* rm -f v2.26.2.tar.gz
* cd git-*
* sudo make install
