### [All precompiled packages](https://github.com/php-opencv/php-opencv-packages)
### [All docker files](https://github.com/php-opencv/php-opencv-examples/tree/master/docker)

### enable php extension after installation / compilation
```
enable php-opencv extension:
echo "extension=opencv.so" > /etc/php/8.0/cli/conf.d/opencv.ini
echo "extension=opencv.so" > /etc/php/8.0/fpm/conf.d/opencv.ini
echo "extension=opencv.so" > /etc/php/8.0/apache2/conf.d/opencv.ini
```
or
```
echo "extension=opencv.so" > /etc/php/7.4/cli/conf.d/opencv.ini
echo "extension=opencv.so" > /etc/php/7.4/fpm/conf.d/opencv.ini
echo "extension=opencv.so" > /etc/php/7.4/apache2/conf.d/opencv.ini
```

### if you compile from source:
```
branches:
master - for php 8.0
php7.4 - for php 7.4
php7.3 - for php 7.3
```

### Installation on ubuntu 20.10 (php 8.0) from sources:
```
apt update && apt install -y pkg-config cmake git php-dev
git clone https://github.com/php-opencv/php-opencv.git
cd php-opencv && phpize && ./configure --with-php-config=/usr/bin/php-config && make && make install
```

### Installation on ubuntu 20.10 (php 7.4) from sources:
```
apt update && apt install -y pkg-config cmake git php-dev
git clone https://github.com/php-opencv/php-opencv.git
cd php-opencv && git checkout php7.4 && phpize && ./configure --with-php-config=/usr/bin/php-config && make && make install
```

### Installation on ubuntu 20.10 (php 7.3) from sources:
```
apt update && apt install -y pkg-config cmake git php-dev
git clone https://github.com/php-opencv/php-opencv.git
cd php-opencv && git checkout php7.3 && phpize && ./configure --with-php-config=/usr/bin/php-config && make && make install
```

### Installation on ubuntu 20.10 (php 8.0) from packages:
```
apt update && apt install -y wget && \
wget https://raw.githubusercontent.com/php-opencv/php-opencv-packages/master/opencv_4.5.0_amd64.deb && dpkg -i opencv_4.5.0_amd64.deb && rm opencv_4.5.0_amd64.deb && \
wget https://raw.githubusercontent.com/php-opencv/php-opencv-packages/master/php-opencv_8.0-4.5.0_amd64.deb && dpkg -i php-opencv_8.0-4.5.0_amd64.deb && rm php-opencv_8.0-4.5.0_amd64.deb
```

### Installation on ubuntu 20.10 (php 7.4) from packages:
```
apt update && apt install -y wget && \
wget https://raw.githubusercontent.com/php-opencv/php-opencv-packages/master/opencv_4.5.0_amd64.deb && dpkg -i opencv_4.5.0_amd64.deb && rm opencv_4.5.0_amd64.deb && \
wget https://raw.githubusercontent.com/php-opencv/php-opencv-packages/master/php-opencv_7.4-4.5.0_amd64.deb && dpkg -i php-opencv_7.4-4.5.0_amd64.deb && rm php-opencv_7.4-4.5.0_amd64.deb
```

### Installation on ubuntu 18.04 from packages:
```
apt update && apt install -y wget && \
wget https://raw.githubusercontent.com/php-opencv/php-opencv-packages/master/opencv_4.0.1_amd64.deb && dpkg -i opencv_4.0.1_amd64.deb && rm opencv_4.0.1_amd64.deb && \
wget https://raw.githubusercontent.com/php-opencv/php-opencv-packages/master/php-opencv_7.2-4.0.1_amd64.deb && dpkg -i php-opencv_7.2-4.0.1_amd64.deb && rm php-opencv_7.2-4.0.1_amd64.deb
```

### Installation on ubuntu 17.10 from packages:
```
apt update && apt install -y wget && \
wget https://raw.githubusercontent.com/php-opencv/php-opencv-packages/master/opencv_3.4_amd64.deb && dpkg -i opencv_3.4_amd64.deb && rm opencv_3.4_amd64.deb && \
wget https://raw.githubusercontent.com/php-opencv/php-opencv-packages/master/php-opencv_7.1-3.4_amd64.deb && dpkg -i php-opencv_7.1-3.4_amd64.deb && rm php-opencv_7.1-3.4_amd64.deb
```

### Hybrid installation on ubuntu 18.04: opencv from packages and php-opencv from sources (approximately 5 minutes):
```
wget https://raw.githubusercontent.com/php-opencv/php-opencv-packages/master/opencv_4.0.1_amd64.deb && dpkg -i opencv_4.0.1_amd64.deb && rm opencv_4.0.1_amd64.deb && \
apt update && apt install -y pkg-config cmake git php-cli php-dev && \
git clone https://github.com/php-opencv/php-opencv.git && \
cd php-opencv && phpize && ./configure --with-php-config=/usr/bin/php-config && make && make install
```

### Installation on centos 7.5 from sources (approximately 30 minutes):
```
yum install -y epel-release http://rpms.remirepo.net/enterprise/remi-release-7.rpm && \
yum-config-manager --enable remi-php70 && \
yum install -y php-cli wget git php-devel make cmake gcc gcc-c++ phpconfig rpm-build rpmdevtools && \
git clone https://github.com/opencv/opencv_contrib.git && git clone https://github.com/opencv/opencv.git && \
cd opencv_contrib && git checkout 3.4 && cd ../opencv && git checkout 3.4 && \
cd .. && mkdir build && cd build && \
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D OPENCV_EXTRA_MODULES_PATH=../opencv_contrib/modules ../opencv && \
make -j4 && make install && cd ../..  && \
echo "/usr/local/lib64" > /etc/ld.so.conf.d/opencv.conf && ldconfig && \
yum -y install centos-release-scl && yum makecache && yum -y install devtoolset-7-gcc devtoolset-7-gcc-c++ && \
scl enable devtoolset-7 bash && \
export PKG_CONFIG=/usr/bin/pkg-config && export PKG_CONFIG_PATH=/usr/local/lib64/pkgconfig && \
git clone https://github.com/php-opencv/php-opencv.git && \
cd php-opencv && phpize && ./configure --with-php-config=/usr/bin/php-config && make && make install && \
echo "extension=opencv.so" > /etc/php.d/opencv.ini
```

#### installation of php-opencv-examples
```
git clone https://github.com/php-opencv/php-opencv-examples.git && cd php-opencv-examples
```
#### start examples
```
php detect_face_by_dnn_ssd.php
```