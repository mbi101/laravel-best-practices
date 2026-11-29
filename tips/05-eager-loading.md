# Avoid N+1 Queries

Eager load relations and stop lazy loading in development.

```php
// AppServiceProvider::boot()
Model::preventLazyLoading(! app()->isProduction());

// Query
$orders = Order::with(['items.product', 'user'])->latest()->paginate(20);
```
