```js

entities: {
    users: {
        1: {
            id: 1,
            firstName: "daVinci",
            email: "mona@lisa.com",
        },
        2: {
            id: 2,
            firstName: "michelangelo",
            email: "sistine@chapel.com",
        },
        3: {
            id: 3,
            firstName: "SherylCrow",
            email: "ifItMakesYouM@happy.com",
        },
    },

    products: {
        1: {
            id: 1,
            name: "The Kiss",
            category: 'art',
            description: "Gustav Klimt, 1908",
            price: 45.00,
        },
        2: {
            id: 2,
            name: "Starry Night",
            category: 'art',
            description: "Van Gogh, 1889",
            price: 45.00,
        },
        3: {
            id: 3,
            name: "Birth of Venus",
            category: 'art',
            description: "Sandro Botticelli",
            price: 45.00,
        },
    },
    cartItems: {
        1: {
            quantity: 3,
            productId: 1,
            options: "8x10",
            userId: 1,
        },
        2: {
            quantity: 12,
            productId: 2,
            options: "8x10",
            userId: 1,
        },
        3: {
            quantity: 2,
            productId: 1,
            options: "8x10",
            userId: 1,
        },
    },
    reviews: {
        1: {
            userId: 1,
            productId: 2,
            rating: 4,
            title: "great product",
            body: "wow art, very style",
        },
        2: {
            userId: 2,
            productId: 6,
            rating: 3,
            title: "not feeling it",
            body: "not my cup of tea"
        },
        3: {
            userId: 5,
            productId: 10,
            rating: 1,
            title: "love it!",
            body: "beautiful",
        },
    },
    ui: {
        loading: true/false
    },
    errors: {
        signIn: ["Incorrect credentials"],
        reviewSubmit: ["Please enter a valid review"],
        signup: ["Please try again, invalid username/password"]
    },
    session: { 
        currentUser: 1
    }
}