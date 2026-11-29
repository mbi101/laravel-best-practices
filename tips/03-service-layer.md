# Service Layer

Put business logic in services and wrap multi-step writes in a transaction.

```php
class OrderService
{
    public function create(array $data, User $user): Order
    {
        return DB::transaction(function () use ($data, $user) {
            $order = $user->orders()->create(['status' => 'pending']);
            $order->items()->createMany($data['items']);

            return $order->load('items');
        });
    }
}
```
