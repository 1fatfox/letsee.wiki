```javascript
{
  entities: {
    products: {
      1: {
        id: 1,
        title: "silk on silk lampshade, blue thread, silk detailed lamp shade"
        description: "silk lampshade with details sewn by hand. fits around most lamps. material: silk and other",
        price: 45,
        owner_id: [5],
        commentIds: [2, 9],
        cartIds: [1],
        (BONUS) ShopId: [1],
      },
      2: {
        id: 2,
        title: "linen bed spread with tie ends"
        description: "100% linen, soft great quality bedspread. hand-wash only! reversible sides, sand & white",
        price: 185,
        owner_id: [4],
        commentsIds: [],
        cartIds: [],
      },
      3: {
        id: 3,
        title: "campfire personalized bug"
        description: "Campfire Mug Personalized Mug, Custom Camp Mug Mountains Hiker Gift Camping Gift // ONE Mug"
        price: 22,
        owner_id: [1],
        commentsIds: [],
        cartIds: [3],
      },
      4: {
        id: 4,
        title: "blue bird painting"
        description: "little blue birds facing the horizon sitting on a fence - 100% bamboo frame"
        price: 35,
        owner_id: [3],
        commentsIds: [],
        cartsIds: [3],
      }
      5: {
        id: 5,
        title: "stress relief dough"
        description: "great stocking stuffer, all organic ingredients infused with essential oils"
        price: 6,
        owner_id: [2],
        commentsIds: [],
        cartsIds: [3],
      }
      6: {
        id: 6,
        title: "garden sign with made out of cedar blue and white"
        description: "100% home made and hand-painted"
        price: 18,
        owner_id: [3],
        commentsIds: [],
        cartsIds: [3],
      }
    },
    users: {
      4: {
        id: 4,
        username: "bella123",
        email: 'bella123@gmail.com',
        productIds: [2],
        comments: [2, 9],
        (BONUS) shopsIds: [1],
        (BONUS) favoriteProductsIds: [1],
        (BONUS) favoriteShopsIds: [2],
      },
      6: {
        id: 6,
        username: "lester",
        email:, 
        productIds: [1],
        authoredCommentIds: [],
        (BONUS) ownedShopsIds: [2],
        (BONUS) favoriteProductsIds: [4],
        (BONUS) favoriteShopsIds: [1],
      }
    }
    carts: {
      1: {
        id: 1,
        userId: 1,
        productIds: [6, 12],
      },
      2: {
        id: 2,
        userId: 3
        productIds: [3, 9],
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    ProductForm: ["Product description cannot be blank"],
  },
  session: { currentUserId: 2 }
};
```