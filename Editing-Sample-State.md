{
    
    entities: {
        users: {
            1: {
                id: 1,
                username: 'Toyojis',
                email: 'toyoji@gmail.com'
            }
            2: {
                id: 2,
                username: 'masksantafe',
                email: 'maskSFE@gmail.com'
            }
            3: {
                id: 3,
                username: 'danronkam',
                email: 'danronkam@gmail.com',
                top_size: 'L'
                waist_size: 32,
                bio: 'chillin, grillin'
            }
        }

        listings: {
            1: {
                id: 1,
                user_id: 1,
                price: 50,
                shipping_price: 15,
                designer_brand: 'Vintage'
                title: 'Vintage 1991 Le Cabaret Sacramento Single Stitch Polo Shirt',
                size: 'S/M'
                category: 'Tops'
                sub_category: 'Polo'
                condition: 'used',
                sold: 'false' 
                description: '',
                tags: ['NOS', 'singlestitch']
            }
            2: {
                id: 2,
                user_id: 1,
                price: 70,
                shipping_price: 15,
                designer_brand: 'Military'
                title: 'Vintage Military Insulated Cold Weather Coat Liner',
                size: 'S/M'
                category: 'Outerwear'
                sub_category: 'Jacket'
                condition: 'used',
                sold: 'false' 
                description: '-Vintage Military -Ideal Natural fade/wear -Soft and worn in -Ideal Boxy cut',
                tags: ['military', 'singlestitch']
            }
            3: {
                id: 3,
                user_id: 1,
                price: 110,
                shipping_price: 0,
                designer_brand: 'Levis'
                title: '1990's LEvis made in usa 501 denim jeans 32 x 34',
                size: '32'
                category: 'Bottoms'
                sub_category: 'Denim'
                condition: 'used',
                sold: 'true' 
                description: '',
                tags: []
            }
        }

        reviews: {
            1: {
                id: 1,
                author_id: 3,
                profile_id: 2,
                list_id: 3,
                body: 'great shipping but these prices are insane dude'
                rating: 3
            }
        }

    }

    ui: {
        loading: true/false,
        modal: true/false
    }

    errors: {
        login: ["Incorrect username or password"],
        listingForm: ["Price cannot be blank", "Shipping cannot be blank", "Brand cannot be blank",
         "Title cannot be blank", "Size cannot be blank", "Category cannot be blank", "Condition cannot be blank"],
        reviews: ["Body cannot be blank", "Rating cannot be blank"]
    }
} 