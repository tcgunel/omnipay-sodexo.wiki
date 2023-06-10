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

/** @var \Omnipay\Sodexo\Message\PurchaseRequest $purchase */
$purchase = $gateway->purchase();

$purchase
    ->setModulusKey('modulus key') // şifreleme için size gönderilen dosya içerisinde bulabilirsiniz.
    ->setExponentKey('exponent key') // şifreleme için size gönderilen dosya içerisinde bulabilirsiniz.
    ->setTxnCode(111111) // OTP kodu.
    ->setAmount('10.12') // Tutar.
    ->setExternalRrn('order_id_1') // Kendi sisteminizde siparişe verdiğiniz id.
    ->setExternalInfo('TST-SUBE-ADI') // Siparişe ait ek bilgi. Opsiyonel.
    ->setGsm(5545510009);

/** @var \Omnipay\Sodexo\Message\PurchaseResponse $purchase_response */
$purchase_response = $purchase->send();

/** @var \Omnipay\Sodexo\Models\PurchaseResponseModel $purchase_response_data */
$purchase_response_data = $purchase_response->getData();

// $purchase_response_data->ResultCode 33 ve 34 durumlarında tekrar payment token alınmalı ve işlem tekrar edilmeli.
```