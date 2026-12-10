# davidlienhard/ftp
🐘 php library for easy use of ftp functions

[![Latest Stable Version](https://img.shields.io/packagist/v/davidlienhard/ftp.svg?style=flat-square)](https://packagist.org/packages/davidlienhard/ftp)
[![Source Code](https://img.shields.io/badge/source-davidlienhard/ftp-blue.svg?style=flat-square)](https://github.com/davidlienhard/ftp)
[![Software License](https://img.shields.io/badge/license-MIT-brightgreen.svg?style=flat-square)](https://github.com/davidlienhard/ftp/blob/master/LICENSE)
[![Minimum PHP Version](https://img.shields.io/badge/php-%3E%3D%208.0-8892BF.svg?style=flat-square)](https://php.net/)
[![CI Status](https://github.com/davidlienhard/ftp/actions/workflows/check.yml/badge.svg)](https://github.com/davidlienhard/ftp/actions/workflows/check.yml)

## Setup

You can install through `composer` with:

```
composer require davidlienhard/ftp:^1
```

*Note: davidlienhard/ftp requires PHP 8.1*

## Secure connections

Connections use explicit FTPS by default. Pass `false` as the optional sixth
argument to `connect()` only when the FTP server requires an unencrypted
connection:

```php
$ftp->connect("ftp.example.com", "username", "password", 21, 30, true);

// Legacy plaintext FTP
$ftp->connect("ftp.example.com", "username", "password", 21, 30, false);
```

## License

The MIT License (MIT). Please see [LICENSE](https://github.com/davidlienhard/ftp/blob/master/LICENSE) for more information.
