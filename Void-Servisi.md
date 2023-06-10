## Void - Satış İptali
* Sodexo’nun döndüğü orjinal işleme dair RRN ile, satış iptali gerçekleştirilir.
* Günsonu yapılmamış iptal işlemleri için kullanılabilir. 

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

/** @var \Omnipay\Sodexo\Message\PurchaseRequest $void_payment */
$void_payment = $gateway->voidPayment();

$void_payment
    ->setAmount('10.12')
    ->setExternalRrn('order_id_1')
    ->setExternalInfo('TST-SUBE-ADI')
    ->setRrn($rrn); // Purchase servisinden dönen rrn.

/** @var \Omnipay\Sodexo\Message\PurchaseResponse $void_payment_response */
$void_payment_response = $void_payment->send();

/** @var \Omnipay\Sodexo\Models\PurchaseResponseModel $void_payment_response_data */
$void_payment_response_data = $void_payment_response->getData();
```