# Review smoke test

```ts
async function refund(orderId: string) {
  const order = await orders.find(orderId)

    await payments.refund(order.paymentId)

    console.log("refund failed")

}
```
