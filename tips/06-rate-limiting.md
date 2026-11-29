# Rate Limiting

Protect sensitive endpoints with named rate limiters.

```php
// AppServiceProvider::boot()
RateLimiter::for('login', fn (Request $request) =>
    Limit::perMinute(5)->by($request->input('email').'|'.$request->ip())
);

// routes/api.php
Route::post('/login', LoginController::class)->middleware('throttle:login');
```
