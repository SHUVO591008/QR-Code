# QR Attendance Scanner

![PHP](https://img.shields.io/badge/PHP-0D1117?style=flat-square&logo=php&logoColor=8892BF)
![MySQL](https://img.shields.io/badge/MySQL-0D1117?style=flat-square&logo=mysql&logoColor=4479A1)
![JavaScript](https://img.shields.io/badge/JavaScript-0D1117?style=flat-square&logo=javascript&logoColor=F7DF1E)

A single-page PHP application that generates QR codes, scans them with a webcam and records each student ID with the scan time.

## How It Works

1. Type a student ID to generate its QR code.
2. Show the code to the webcam.
3. The page submits the scanned value and stores it in MySQL.
4. The table lists every recorded scan.

## Technology Stack

PHP (mysqli), MySQL, Bootstrap 3, jQuery, QRCode.js, Instascan

## Installation

1. Clone the repository into your web server directory, for example `htdocs` in XAMPP:

   ```bash
   git clone https://github.com/SHUVO591008/QR-Code.git
   ```

2. Create the database. This schema matches the queries in `index.php`:

   ```sql
   CREATE DATABASE myscanner;
   USE myscanner;
   CREATE TABLE student_scanner (
     id INT AUTO_INCREMENT PRIMARY KEY,
     student_id VARCHAR(100) NOT NULL,
     time DATETIME NOT NULL
   );
   ```

3. Update the connection on line 2 of `index.php` if your MySQL login is different.
4. Open `http://localhost/QR-Code/` and allow camera access. Browsers allow the camera only on `localhost` or HTTPS.

## Security Notes

Queries use prepared statements and output is escaped. This is a local demo without a login, so do not expose it publicly.

## License

No license has been chosen for this repository. The bundled libraries keep their own licenses.
