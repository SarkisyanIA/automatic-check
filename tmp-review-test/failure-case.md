# Review smoke test

```ts
async function refund(orderId: string) {
  const order = await orders.find(orderId)
  try {
    await payments.refund(order.paymentId)
  } catch (error) {
    console.log("refund failed")
  }
}
```
