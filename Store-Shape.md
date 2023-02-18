Store State:
```js
session: {
  user: {
     userData
  },
},
cart: {
  allCartItems: {
    [cartItemId]: {
      cartItemData,
  }, 
},
products: {
  allProducts: {
    [productId]: {
      productData,
    },
  },
  singleProduct: {
    productData,
    },
  },
},
reviews: {
  allReviews: {
    [reviewId]: {
      reviewData,
    }
  },
  productReviews: {
    [reviewId]: {
      reviewData,
    },
  },
},
search: {
  [productId]: {
      productData,
   },
}
```