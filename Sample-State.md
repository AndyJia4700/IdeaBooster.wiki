Sample State below

***

{

    entities: {

        users: {
            1: {
                id: 1,
                username: 'Ana',
                email: 'ana@gmail.com'
            }

            2: {
                id: 2,
                username: 'Bob',
                email: 'bob@gmail.com'
            }

        },

        projects: {
            1: {
                id: 1,
                creator_id: 1,
                title: 'Ana first rocket Design'
                subtitle: 'Ana Space mission, bla bla bla'
                category_id: 3, //(refer category 'Design & Tech')
                location_id: 1, //(refer location 'New York')
                funding_goal: 54321,
                launch_date: 06/01/2022, //(optional could be null)
                end_date: 05/01/2022

            }

            2: {
                id: 2,
                creator_id: 1,
                title: 'Ana second rocket Design'
                subtitle: 'Ana Mars mission, bla bla bla'
                category_id: 3, //(refer category 'Design & Tech')
                location_id: 1, //(refer location 'New York')
                funding_goal: 65432,
                launch_date: 07/01/2022, //(optional could be null)
                end_date: 06/01/2022
            }
        },

        rewards: {
            1: {
                id: 1,
                project_id: 1,
                title: 'Ana first rocket Reward',
                pledge_amount: 500,
                description: 'Rocket Ticket',
                estimated_delivery: '06/01/2022',
                shipping_option: 'online',
                reward_quantity: 100,
                time_limit: 04/01/2022
   is this ok? ****backer_ids: [[32,100], [5,100], [21,50] ....] (return an array of [backers.id, pledge amount])
            }
        },

        categories: {

            3: {
                id: 3,
                category_name: 'Design & Tech'
            }
        },

        locations: {
            1: {
                id: 1,
                location: 'New York'
            }
        },
    },



    ui: {
            loading: true/false
    },

    errors: {
            login: ['Incorrect username/password combination'],
    },

    session: {
            current_user_id: 1
    }
}


