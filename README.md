# Yii2 Console Bootstrap
[![Latest Stable Version](https://poser.pugx.org/horat1us/yii2-console-bootstrap/version)](https://packagist.org/packages/horat1us/yii2-console-bootstrap)
[![Total Downloads](https://poser.pugx.org/horat1us/yii2-console-bootstrap/downloads)](https://packagist.org/packages/horat1us/yii2-console-bootstrap)
[![Test & Lint](https://github.com/horat1us-oss/yii2-console-bootstrap/actions/workflows/php.yml/badge.svg?branch=master)](https://github.com/horat1us-oss/yii2-console-bootstrap/actions/workflows/php.yml)
[![codecov](https://codecov.io/gh/horat1us-oss/yii2-console-bootstrap/branch/master/graph/badge.svg)](https://codecov.io/gh/horat1us-oss/yii2-console-bootstrap)
[![License](https://poser.pugx.org/horat1us/yii2-console-bootstrap/license)](https://packagist.org/packages/horat1us/yii2-console-bootstrap)

This package implements bootstrap to allow automatically attaching console controllers to Yii2 Console Applications.

## Installation

```php
composer require horat1us/yii2-console-bootstrap:^1.0
```

## Usage

```php
<?php

use Horat1us\Yii\Console\Bootstrap;

class YourBootstrap extends Bootstrap
{
    public bool $allowOverride = true; // default false
    public array $controllerMap = [
        'route' => [
            'class' => YourController::class,
        ]
    ];
}

```

## License
[MIT](./LICENSE)
