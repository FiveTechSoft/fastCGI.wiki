sudo git clone https://github.com/VisualAwarenessTech/fcgi-2.4.1

Install fastCGI for Apache:

wget https://mirrors.edge.kernel.org/ubuntu/pool/multiverse/liba/libapache-mod-fastcgi/libapache2-mod-fastcgi_2.4.7~0910052141-1.2_amd64.deb

sudo dpkg -i libapache2-mod-fastcgi_2.4.7~0910052141-1.2_amd64.deb

sudo a2enmod fastcgi

2 intento:

wget http://apache.uvigo.es//httpd/mod_fcgid/mod_fcgid-2.3.9.tar.gz

tar xvf mod_fcgid-2.3.9.tar.gz

cd mod_fcgid-2.3.9

./configure.apxs

make

sudo make install
