```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Aman",
        LastName: "Kaur"
        email: "aman@gmail.com"
      }
    },
    cart: {
      1: {
        id: 1,
        qty: 3,
        price: 19.90,
        customerId: 1,
        productId: 1
        imageUrls: "https//google.com"
      }
    }
    products: {
      winterEspresso: 
      {
        id: 1,
        productName: "Winter Espresso"
        productType: "dark"
        description: "Light coffee"
        price: 19,
        imageUrls: "https//google.com"
      }
    }
    reviews: {
      1: {
        id: 1,
        reviewerName: "Aman Kaur"
        title: "Nice Coffee"
        body: "I never tasted this type of coffee in my life"
        rating: 5
        productId: 1,
        reviewerId: 1
      }
    }
  }
    ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid email or password"],
    signup: ["Invalid email or password"],
    reviewForm: ["Missing field(s) in review"]
  },
  session: { currentUserId: 1 }
}
```