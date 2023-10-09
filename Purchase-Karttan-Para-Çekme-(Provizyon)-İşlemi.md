```php
// 3D işlemi başarıyla tamamlandığında, banka tarafında $_POST gelir.
$enrollment_result = new \Omnipay\Vakifbank\Models\EnrollmentResultModel($_POST);

/** @var \Omnipay\Vakifbank\Gateway $gateway */
$gateway = \Omnipay\Omnipay::create('Vakifbank');

$gateway
    ->setMerchantId($enrollment_result->MerchantId)
    ->setPassword('PASSWORD')
    ->setTerminalNo('TERMINAL_NO')
    ->setSecure(true)
    ->setTestMode(true);

/** @var \Omnipay\Vakifbank\Message\PurchaseRequest $purchase */
$purchase = $gateway->purchase();

$purchase
    ->setCurrency(\Omnipay\Vakifbank\Constants\CurrencyCodes::asString((int) $enrollment_result->PurchCurrency))
    ->setAmount(number_format($enrollment_result->PurchAmount / 100, 2, '.', ''))
    ->setTransactionId(time()) // Her yapılan istek için unique olmak zorunda.
    ->setTransactionType(\Omnipay\Vakifbank\Constants\TransactionTypes::SALE)
    ->setEci($enrollment_result->Eci)
    ->setCavv($enrollment_result->Cavv)
     // Enrollment işlemini başlatırken kullandığınız transaction id.
    ->setTransactionReference('TRANSACTION_REFERENCE')
    ->setOrderId('ORDERID')
    ->setClientIp('127.0.0.1')
    ->setTransactionDeviceSource(\Omnipay\Vakifbank\Constants\TransactionDeviceSources::ECOMMERCE);

$card = (new \Omnipay\Common\CreditCard())
    ->setNumber('4938400008750000')
    ->setCvv('030')
    ->setExpiryYear('2030')
    ->setExpiryMonth('01')
    ->setName('CARD HOLDER NAME');

$purchase->setCard($card);

/** @var \Omnipay\Vakifbank\Message\PurchaseResponse $purchase_response */
$purchase_response = $purchase->send();

var_dump($purchase_response->getData());

if ($purchase_response->isSuccessful()){

    // Para çekme işlemi başarılı.

}else{

    // Hata oluştu.
    $purchase_response->getMessage();
}
```
