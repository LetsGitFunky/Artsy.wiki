```js

entities: {
    users: {
        1: {
            id: 1,
            username: "daVinci",
            email: "mona@lisa.com",
        },
        2: {
            id: 2,
            username: "michelangelo",
            email: sistine@chapel.com",
        },
        3: {
            id: 3,
            username: "SherylCrow",
            email: "ifItMakesYouM@happy.com",
        },
    },

/////////////////////////////////////////////////////
    products: {
        1: {
            id: 1,
            name: "The Kiss",
            category: 'symbolist'
            description: "Gustav Klimt, 1908",
            price: 45.00,
        },
        2: {
            id: 2,
            name: "Starry Night",
            category: 'impressionist'
            description: "Van Gogh, 1889",
            price: 45.00,
        },
        3: {
            id: 3,
            name: "Birth of Venus",
            category: 'renaissance'
            description: "Sandro Botticelli",
            price: 45.00,
        },
    },
    cartItems: {
        1: {
            quantity: 3,
            productId: 1,
            userId: 1,
        },
        2: {
            quantity: 12,
            productId: 2,
            userId: 2,
        },
        3: {
            quantity: 2,
            productId: 1,
            userId: 3,
        },
    },
    reviews: {
        1: {
            userId: 1,
            productId: 2,
            rating: 4.5,
            comment: "wow art, very style",
        },
        2: {
            userId: 2,
            productId: 6,
            rating: 3,
            comment: "not my cup of tea"
        },
        3: {
            userId: 5,
            productId: 10,
            rating: 1.3,
            comment: "I don't get it",
        },
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect credentials"],
        reviewSubmit: ["Please enter a valid review"],
        signup: ["Please try again, invalid username/password"]
    },
    session: { 
        currentUser: 1
    }
}