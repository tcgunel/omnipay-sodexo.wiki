```php
/** @var \Omnipay\Sodexo\Gateway $gateway */
$gateway = Omnipay::create('Sodexo');

$gateway
    ->setUsername('USERNAME')
    ->setPassword('PASSWORD')
    ->setMerchantNo('111111')
    ->setTerminalNo('222222')
    ->setToken('login token') // Login servisinden alınan token burada kullanılır.
    ->setTestMode(true);

/** @var \Omnipay\Sodexo\Message\CreateActionTokenResponse $create_action_token_response */
$create_action_token_response = $gateway->createActionToken()->send();

/** @var \Omnipay\Sodexo\Models\CreateActionTokenResponseModel $create_action_token_data */
$create_action_token_data = $create_action_token_response->getData();
```