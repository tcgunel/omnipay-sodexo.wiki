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

/** @var \Omnipay\Sodexo\Message\RefundRequest $refund */
$refund = $gateway->refund();

$refund
    ->setAmount('10.12')
    ->setExternalRrn('order_id_1')
    ->setExternalInfo('TST-SUBE-ADI')
    ->setOriginalRrn('rrn'); // Purchase servisinden dönen rrn buraya girilir.

/** @var \Omnipay\Sodexo\Message\RefundResponse $refund_response */
$refund_response = $$refund->send();

/** @var \Omnipay\Sodexo\Models\RefundResponseModel $refund_response_data */
$refund_response_data = $refund_response->getData();
```