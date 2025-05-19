# Normal flow

[demo](https://github.com/benzookapi/shopify-payments-app-sample/assets/899580/4e70818b-0ec1-4866-9e04-c28136245d7a)

# Overselling protection

## Before Overselling protection supported = without payment session confirmation
[Demo](https://github.com/user-attachments/assets/8893c550-c6fd-4598-831e-5c6cfa0f80f0)

- **5** order created for **2** stocks with **3** overselling = **-3** stocks from **5** browser tabs.

## After Overselling protection supported = with payment session confirmation
[Demo](https://github.com/user-attachments/assets/3a2cd28c-0814-42f3-8fb6-7d18a7e26801)

- **2** order created for **2** stocks with **0** overselling = **0** stocks from **5** browser tabs. (**20+** browser tab test made 0 overselling too.)
- [Implementation details](../blob/master/docs/session_confirmation_process.md)

