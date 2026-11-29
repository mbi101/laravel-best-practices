# Feature Tests for APIs

Cover every endpoint with a feature test.

```php
public function test_user_can_create_order(): void
{
    $user = User::factory()->create();
    $product = Product::factory()->create();

    $this->actingAs($user)
        ->postJson('/api/orders', ['items' => [['product_id' => $product->id, 'qty' => 2]]])
        ->assertCreated()
        ->assertJsonPath('data.status', 'pending');
}
```
