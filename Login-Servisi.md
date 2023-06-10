```php
/** @var \Omnipay\Sodexo\Gateway $gateway */
$gateway = Omnipay::create('Sodexo');

$gateway
    ->setUsername('USERNAME')
    ->setPassword('PASSWORD')
    ->setMerchantNo('111111')
    ->setTerminalNo('222222')
    ->setTestMode(true);

/** @var \Omnipay\Sodexo\Message\LoginResponse $login_response */
$login_response = $gateway->login()->send();

/** @var \Omnipay\Sodexo\Models\LoginResponseModel $login_data */
$login_data = $login->getData();
```