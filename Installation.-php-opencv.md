### info for you if you compile from source:
```
branches:
master - for php 8.0
php7.4 - for php 7.4
php7.3 - for php 7.3
```

### don't forget to enable php extension after installation / compilation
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