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
                user_id:3,
                likes: 2
            },
            22: {
                id: 22,
                title:'study with me for 1 hour',
                description:'Hey guys, here's a study vlog with Lofi music.',
                user_id:2,
                likes: 2
            },
            23: {
                id: 23,
                title:'a productive day',
                description:'Hey guys, I hope you enjoyed the video!',
                user_id:1,
                likes: 3
            }
        },
        comments:{
            31:{
                id: 31,
                body:'I like your video!',
                author_id:3,
                video_id:1
            },
            32:{
                id: 32,
                body:'I really like to study with your video!',
                author_id:1,
                video_id:2
            },
            33:{
                id: 33,
                body:'Like the bgm!',
                author_id:2,
                video_id:3
            },
        }
        likes:{
            1:{
                id: 1,
                user_like:true,
                user_id:3,
                video_id:1
            },
            2:{
                id: 2,
                user_like:false,
                user_id:2,
                video_id:1
            },
            3:{
                id: 3,
                user_like:true,
                user_id:2,
                video_id:3
            },
            4:{
                id: 4,
                user_like:false,
                user_id:1,
                video_id:2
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