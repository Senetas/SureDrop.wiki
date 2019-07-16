# Install linux

Install any version of linux, Ubuntu was used for this test

# Download and Build the c-icap Main Binary Source

Download:
http://sourceforge.net/projects/c-icap/files/c-icap/0.5.x/c_icap-0.5.5.tar.gz/download
from
http://c-icap.sourceforge.net/download.html

```
$> cd ~\Downloads
$> gunzip c_icap-0.5.5.tar.gz
$> tar -xvf c_icap-0.5.5.tar
$> cd c_icap-0.5.5/
$> ./configure --prefix=/usr/local/c-icap
$> make
$> sudo make install
```

# Download and Build the c-icap Modules Source

Download:
http://sourceforge.net/projects/c-icap/files/c-icap-modules/0.5.x/c_icap_modules-0.5.3.tar.gz/download
from
http://c-icap.sourceforge.net/download.html

```
$> gunzip c_icap_modules-0.5.3.tar.gz
$> tar -xvf c_icap_modules-0.5.3.tar
$> cd c_icap_modules-0.5.3
$> ./configure --with-c-icap=/usr/local/c-icap --prefix=/usr/local/c-icap

$> make
$> sudo make install
```

# Edit the configuration file
```
$> sudo vi /usr/local/c-icap/etc/c-icap.conf
```
And add the following line at the bottom.
```
Include srv_url_check.conf
```





Running:

#debug
$> sudo /usr/local/c-icap/bin/c-icap -N -D -d 10

#normal
$> sudo /usr/local/c-icap/bin/c-icap


Add the module in at the end of the c-icap-conf:

Include virus_scan.conf

Edit the service alias to = “service”
