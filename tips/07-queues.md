# Queue Slow Work

Send emails, notifications and heavy jobs to the queue.

```php
class SendInvoiceEmail implements ShouldQueue
{
    use Queueable;

    public int $tries = 3;
    public int $backoff = 60;

    public function __construct(public Order $order) {}

    public function handle(): void
    {
        Mail::to($this->order->user)->send(new InvoiceMail($this->order));
    }
}

SendInvoiceEmail::dispatch($order)->afterCommit();
```
