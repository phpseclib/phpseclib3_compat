# phpseclib3_compat

[![CI Status](https://github.com/phpseclib/phpseclib3_compat/actions/workflows/ci.yml/badge.svg?branch=main&event=push "CI Status")](https://github.com/phpseclib/phpseclib3_compat/actions/workflows/ci.yml?query=branch%3Amain)

phpseclib 3.0 polyfill built with phpseclib 4.0

## Overview

phpseclib 4.0 breaks backwards compatibility with phpseclib 3.0. So let's say you wanted to use phpseclib 4.0 whilst some of your other dependencies still use phpseclib 3.0. What would you do in that instance?

That's where phpseclib3_compat comes into play. Require phpseclib/phpseclib3_compat:~1.0 and your dependencies will magically start using phpseclib 4.0 even if they don't know it.

Using phpseclib3_compat will actually bring a few enhancements to your dependencies. For example, phpseclib3_compat parses X.509 certificates, CSRs and CRLs with phpseclib 4.0's ASN.1 parser, which uses considerably less memory than phpseclib 3.0's.

Consider this code sample:

```php
use phpseclib3\File\X509;

$x509 = new X509;
$crl = $x509->loadCRL(file_get_contents('bigcrl.crl'));
```

With a 2.3 MB CRL listing 41,326 revoked certificates, phpseclib 3.0 peaks at 282 MB of memory whereas phpseclib3_compat peaks at 104 MB.

Signature validation is likewise done by phpseclib 4.0, so `validateSignature()` gets phpseclib 4.0's checks, including name constraints, which phpseclib 3.0 doesn't check.

`ASN1::decodeBER()`, `ASN1::asn1map()` and `ASN1::encodeDER()` are not emulated. They're niche, and phpseclib 4.0's ASN.1 handling is different enough that supporting them would mean bundling a copy of phpseclib 3.0's ASN1 class rather than emulating it.

## A note on Exceptions

phpseclib3_compat throws phpseclib 4.0's exceptions. Where phpseclib 3.0 and phpseclib 4.0 have an exception with the same name (eg. `NoKeyLoadedException` and `TimeoutException`), the phpseclib 3.0 exception is an alias of the phpseclib 4.0 one, so `catch (\phpseclib3\Exception\NoKeyLoadedException $e)` still works.

Other exceptions might not be the same as the ones phpseclib 3.0 threw. All of them extend `\RuntimeException`, as all of phpseclib 3.0's did, but if your code catches more specific exceptions, like `\LengthException` or `\UnexpectedValueException`, it might not catch what it used to.

## Installation

phpseclib3_compat requires PHP 8.1 or later, since phpseclib 4.0 does.

With [Composer](https://getcomposer.org/):

```
composer require phpseclib/phpseclib3_compat:~1.0
```
