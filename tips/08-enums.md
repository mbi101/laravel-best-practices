# Use Enums for Statuses

Replace magic strings with backed enums and model casts.

```php
enum OrderStatus: string
{
    case Pending = 'pending';
    case Paid = 'paid';
    case Cancelled = 'cancelled';
}

class Order extends Model
{
    protected function casts(): array
    {
        return ['status' => OrderStatus::class];
    }
}
```
