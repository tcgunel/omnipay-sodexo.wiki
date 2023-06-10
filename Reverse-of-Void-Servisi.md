## Reverse of Void - İptalin teknik iptali
* Herhangi bir sebepten dolayı, (V ile call edilmiş) Sodexo ödeme iptal methodundan yanıt alınamaz ise, kullanıcıya işlem başarısız olarak görüntülenmeli ve ExternalRRN ile işlemin teknik iptal yapılmalıdır.

```php
/** @var \Omnipay\Sodexo\Gateway $gateway */
$gateway = Omnipay::create('Sodexo');

$gateway
    ->setUsername('USERNAME')
    ->setPassword('PASSWORD')
    ->setMerchantNo('111111')
    ->setTerminalNo('222222')
    ->setToken('action token') // Create action token servisinden alınan token burada kullanılır.
    ->setTestMode(true);

/** @var \Omnipay\Sodexo\Message\PurchaseRequest $reverse_of_void_payment */
$reverse_of_void_payment = $gateway->reverseOfVoidPayment();

$reverse_of_void_payment
    ->setAmount('10.12')
    ->setExternalRrn('order_id_1')
    ->setExternalInfo('TST-SUBE-ADI');

/** @var \Omnipay\Sodexo\Message\PurchaseResponse $reverse_of_void_payment_response */
$reverse_of_void_payment_response = $reverse_of_void_payment->send();

/** @var \Omnipay\Sodexo\Models\PurchaseResponseModel $reverse_of_void_payment_response_data */
$reverse_of_void_payment_response_data = $reverse_of_void_payment_response->getData();
```