```JS
{
   entities: {
        users: { 
            1: {
                id: 1,
                username:'abc',
                email:'abc@mail.com'
            },
            2: {
                id: 2,
                username:'opq',
                email:'opq@mail.com'
            },
            3: {
                id: 3,
                username:'xyz',
                email:'xyz@mail.com'
            }
        },
        videos: { 
            21: {
                id: 21,
                title:'study with me/calm piano/Pomodoro',
                description:'Let's study together!',
                userId:3,
                likes: 2
            },
            22: {
                id: 22,
                title:'Study with me for 1 hour',
                description:'Hi guys, here's a study vlog with Lofi music.',
                userId:2,
                likes: 2
            },
            23: {
                id: 23,
                title:'A productive day',
                description:'Hey guys, I hope you enjoyed the video!',
                userId:1,
                likes: 3
            }
        },
        comments:{
            31:{
                id: 31,
                body:'I like your video!',
                authorId:3,
                videoId:1
            },
            32:{
                id: 32,
                body:'I really enjoy studying with your video!',
                authorId:1,
                videoId:2
            },
            33:{
                id: 33,
                body:'I like the bgm!',
                authorId:2,
                videoId:3
            },
        }
        likes:{
            1:{
                id: 1,
                userLike:true,
                userId:3,
                videoId:1
            },
            2:{
                id: 2,
                userLike:false,
                userId:2,
                videoId:1
            },
            3:{
                id: 3,
                userLike:true,
                userId:2,
                videoId:3
            },
            4:{
                id: 4,
                userLike:false,
                userId:1,
                videoId:2
            }
        }
    },
    session: {
        currentUser: 1
    },
    ui: {
        modal: true
    },
    errors: {
        userErrors: ['Incorrect username/email/password'],
        sessionErrors: ['session expired']
    }
}
```