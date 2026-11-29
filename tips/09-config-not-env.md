# Read Config, Not env()

Call env() only inside config files so config caching works.

```php
// config/services.php
'payment' => [
    'key' => env('PAYMENT_KEY'),
],

// Anywhere in the app
$key = config('services.payment.key');
```
