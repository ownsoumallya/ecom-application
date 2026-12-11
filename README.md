# Commonplace — Redux Toolkit storefront

A standalone e-commerce assignment built with React and Redux Toolkit. It uses the Fake Store API for its product catalog.

## Run locally

```bash
npm install
npm run dev
```

## Redux Toolkit features

- `configureStore`, four slices, and `createAsyncThunk` for product requests.
- `createEntityAdapter` stores products in normalized form.
- `extraReducers` tracks pending, fulfilled, and rejected API states.
- Memoized selectors calculate filtered product results and cart subtotal, discount, tax, and total.
- Custom middleware logs dispatched actions and async lifecycle actions to the browser console.
- Cart and simulated session persist in local storage. Cart state rehydrates on refresh.
- Simulated email sign-in protects checkout and order history. Checkout creates a confirmation in order history.

Discount code: `WELCOME10`. Shipping is complimentary at $75. Tax is simulated at 8%.
