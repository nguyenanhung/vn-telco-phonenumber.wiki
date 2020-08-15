# Vietnam Phone number
Library detect carrier Vietnam telco: Viettel, Vina, MobiFone...

Format Phone number

Library use libphonenumber by Google, version PHP by giggsey

### Installation

**Manual install**

Step 1: Save library to your project

```shell
cd /your/to/path
wget https://github.com/nguyenanhung/vn-telco-phonenumber/archive/master.zip
unzip master.zip
```

Step 2: Init to Project

```php
<?php 
require '/your/to/path/Phone_number.php';
use \nguyenanhung\VnTelcoPhoneNumber\Phone_number;

$phone = new Phone_number();

```

**Install with composer**

Step 1: Install package

```shell
composer require nguyenanhung/vn-telco-phonenumber
```

Step 2: Init to Project

```php
<?php 
require '/your/to/path/vendor/autoload.php';
use \nguyenanhung\VnTelcoPhoneNumber\Phone_number;
$phone = new Phone_number();
```