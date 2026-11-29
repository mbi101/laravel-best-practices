# Thin Controllers

Keep controllers small: validate with a FormRequest, delegate work to a service, return a resource.

```php
class OrderController extends Controller
{
    public function store(StoreOrderRequest $request, OrderService $orders): OrderResource
    {
        $order = $orders->create($request->validated(), $request->user());

        return new OrderResource($order);
    }
}
```
