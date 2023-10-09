```php
/** @var \Omnipay\Vakifbank\Gateway $gateway */
$gateway = Omnipay::create('Vakifbank');

$gateway
    ->setMerchantId('USERNAME')
    ->setPassword('PASSWORD')
    ->setSecure(true)
    ->setTestMode(true);

/** @var \Omnipay\Vakifbank\Message\EnrollmentRequest $enrollment */
$enrollment = $gateway->enrollment();

$enrollment
    ->setCurrency('TRY') // TRY, USD, GBP, EUR...
    ->setAmount('10.12')
    ->setTransactionId(time()) // Her yapılan istek için unique olmak zorunda.
    ->setOrderId('ORDERID') // 
    ->setReturnUrl('http://local.test/success.php')
    ->setCancelUrl('http://local.test/failure.php');;
    
$card = new \Omnipay\Common\CreditCard();
$card
    ->setNumber('4938400008750000')
    ->setExpiryYear('2030')
    ->setExpiryMonth('01');

$enrollment->setCard($card);

/** @var \Omnipay\Vakifbank\Message\PurchaseResponse $enrollment_response */
$enrollment_response = $enrollment->send();

if ($enrollment_response->isRedirect()){

    // Gerekli html form oluşturulup, JS ile otomatik submit edilir.
    // Banka 3d sayfasına yönlenir.
    // Kart 3d programına dahil olduğu durumda, setReturnUrl adresine yönlenir.
    // setReturnUrl adresinde karttan para çekilmesi (provizyon) işlemi yapılmalı.
    $enrollment_response->redirect();

}
```