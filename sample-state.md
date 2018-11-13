```javascript
{
  entities: {
    products: {
      1: {
        id: 1,
        title: "silk on silk lampshade, blue threaded silk details along v cool vintage lampshade"
        description: "silk lampshade with details sewn by hand. fits around most lamps. material: silk and other",
        image_url: "",
        price: 45,
        ownerId: 5,
        shop: 'HomeWarmers',
        commentIds: [2, 9],
      },
      2: {
        id: 2,
        title: "linen bed spread with tie ends"
        description: "100% linen, soft great quality bedspread. hand-wash only! reversible sides, sand & white",
        image_url: "",
        price: 185,
        owner_id: 4,
        shop: 'myRoom',
        commentsIds: [],
      },
      3: {
        id: 3,
        title: "campfire personalized bug"
        description: "Campfire Mug Personalized Mug, Custom Camp Mug Mountains Hiker Gift Camping Gift // ONE Mug"
        image_url: "",
        price: 22,
        ownerId: 1,
        shop: 'goodTogo'
        commentsIds: [],
      },
      4: {
        id: 4,
        title: "Hummingbird art, blue wall art, watercolor painting, bird art, flying birds, watercolor art, large wall art, bird wall art, large canvas art"
        description: "Hummingbird Art. Blue Flying Bird Prints. Large Watercolor Wall Art. Set Of 2 Prints. Copy of original painting. Paper. Set of 2 prints"
        image_url: "",
        price: 35,
        ownerId: 3,
        shop: 'MyGallerWall'  
        commentsIds: [],
      }
      5: {
        id: 5,
        title: "stress relief dough"
        description: "great stocking stuffer, all organic ingredients infused with essential oils"
        image_url: "",
        price: 6,
        ownerId: 2,
        shop: 'EasyPeezy',
        commentsIds: [],
      }
      6: {
        id: 6,
        title: "garden sign with made out of cedar blue and white"
        description: "100% home made and hand-painted"
        price: 18,
        ownerId: 3,
        shop: 'MyGallerWall',
        commentsIds: [],
      }
    },
    users: {
      4: {
        id: 4,
        username: "bella123",
        email: 'bella123@gmail.com',
        cart_id:,
        shop:,
        productIds: [2],
        password_digest:,
        session_token:
      },
      5: {
        id: 5,
        username: "geniebird2",
        email: 'geniebird23@gmail.com',
        cart_id:,
        shop:,
        productIds: [2],
        password_digest:,
        session_token:
      },
      6: {
        id: 6,
        username: "lester",
        email:,
        cart_id:,
        shop:,
        productIds: [1],
        password_digest:,
        session_token:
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