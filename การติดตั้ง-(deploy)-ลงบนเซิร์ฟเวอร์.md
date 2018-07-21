หากไม่ประสงค์จะใช้เซิร์ฟเวอร์ที่มีให้ นอกจากจะเขียน backend มาให้สอดรับกับความต้องการของตัวเองแล้ว นิสิตสามารถติดตั้ง Backend นี้บนเซิร์ฟเวอร์ในเครือข่าย (local server) หรือเซิร์ฟเวอร์ใดๆ ของตนเอง

เอกสารการติดตั้งนี้อยู่บนพื้นฐานว่านิสิตมีเครื่องเซิร์ฟเวอร์ที่ติดตั้ง LAMP Stack เรียบร้อย และสามารถรีโมทเข้าไปแก้การตั้งค่าของ Apache2 รวมถึงติดตั้งแพคเกจเพิ่มเติม หากยังไม่มีเซิร์ฟเวอร์ดังกล่าว สามารถติดตั้งได้ตามเอกสารนี้

[https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-ubuntu-18-04](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-ubuntu-18-04)

เอกสารนี้เขียนโดยยึดอยู่บน Ubuntu 18.04 เป็นหลัก 

# ความต้องการพื้นฐาน

เนื่องจาก backend ถูกเขียนด้วย Laravel จึงมีความต้องการพื้นฐานเทียบเท่ากับ Laravel 5.6 ซึ่งต้องการแพคเกจดังนี้

* PHP >= 7.1.3
* OpenSSL PHP Extension
* PDO PHP Extension
* Mbstring PHP Extension
* Tokenizer PHP Extension
* XML PHP Extension
* Ctype PHP Extension
* JSON PHP Extension

ทดลองลง packages เหล่านี้ผ่าน package manager (ในที่นี้ใช้ `apt`)

```
sudo apt install php-mysql php-mbstring php-xml php-tokenizer php-xml php-ctype php-json
```

# โคลน backend

เข้าไปที่ webroot ของท่าน (โดยปกติเป็น `/var/www/html`) แล้วทำการโคลน repository นี้เข้าสู่เครื่อง

```
cd /var/www/
git clone https://github.com/srakrn/exceed-2018-backend.git
```

ควรจะได้โฟลเดอร์ `/var/www/exceed-2018-backend` ให้เข้าไปที่โฟลเดอร์ดังกล่าว ให้ทดลองรันคำสั่ง `php artisan` ไม่ควรมีข้อผิดพลาดใดๆ เกิดขึ้น

# ตั้งค่าความปลอดภัย

สร้างไฟล์ `.env` แล้วคัดลอกโค้ดด้านล่างนี้ลงไป

```
APP_NAME=Exceed 2018 Backend
APP_ENV=production
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost

LOG_CHANNEL=stack

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=homestead
DB_USERNAME=homestead
DB_PASSWORD=secret

BROADCAST_DRIVER=log
CACHE_DRIVER=file
SESSION_DRIVER=file
SESSION_LIFETIME=120
QUEUE_DRIVER=sync
```

ให้แก้ `APP_URL` ให้ถูกต้อง และแก้ไขการเชื่อมต่อฐานข้อมูล (`DB_*`) ให้เรียบร้อย

เสร็จแล้วรันคำสั่ง

```
php artisan key:generate 
```

เปิดไฟล์ `.env` อีกครั้ง บรรทัด `APP_KEY` ควรเป็นสตริง base64 สุ่มๆ

# จัดเตรียมฐานข้อมูล

รันคำสั่งสองคำสั่งด้านล่างเพื่อจัดเตรียมฐานข้อมูล

```
php artisan migrate
php artisan db:seed --class=PreferencesTableSeeder
```

# ทดลองรัน

ทดลองรัน test server ด้วยคำสั่งด้านล่าง

```
php artisan serve
```

ณ ตอนนี้ backend ควรจะเข้าได้ตามปกติ

__หากขี้เกียจพอ จะหยุดตั้งแต่ขั้นตอนนี้เลยก็ได้__ ให้ใช้ตัวจัดการ process ของลินุกซ์ (เช่น `tmux`, `screen`, `nohup`) ในการรัน test server ไว้เป็น background process แต่หากอยากให้เนี้ยบจริงๆ ก็สามารถที่จะรันผ่าน Apache ได้

# การตั้งค่า Apache

ให้ทำการเพิ่ม `VirtualHost` ดังกล่าวใส่ใน configuration files ของ Apache (โดยปกติจะอยู่ที่ `/etc/apache2/sites-available/000-default.conf`

```
<VirtualHost *:80>
	ServerName YOUR_SERVER_URL

	ServerAdmin administrator@YOUR_DOMAIN
	DocumentRoot /var/www/exceed-2018-backend/public

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

<directory /var/www/exceed-2018-backend>
	AllowOverride all
        Require all granted
        Options +followsymlinks 
</directory>
```

เสร็จแล้วทำ syntax check ซึ่งไม่ควรจะขึ้น error

```
sudo apachectl syntaxcheck
```

หากไม่ขึ้น error ให้ทำการรีโหลด Apache

```
sudo service apache2 reload
```