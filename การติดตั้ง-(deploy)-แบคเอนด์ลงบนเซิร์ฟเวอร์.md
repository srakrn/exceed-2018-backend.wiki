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

`sudo apt install php-mysql php-mbstring php-xml php-tokenizer php-xml php-ctype php-json`

# โคลน backend

เข้าไปที่ webroot ของท่าน (โดยปกติเป็น `/var/www/html`) แล้วทำการโคลน repository นี้เข้าสู่เครื่อง

`git clone https://github.com/srakrn/exceed-2018-backend.git`

(เดี๋ยวมาเขียนต่อ)
