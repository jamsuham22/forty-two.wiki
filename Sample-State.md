# Sample State
<pre>
{
  entities: {
    photos: {
      1: {
        id: 1,
        img_url: "/assets/photo/photo1.jpg"
        artist_id: 3,
        title: 'cool pic'
        description: 'first picture ever'
      },
      2: {
        id: 3,
        img_url: "/assets/photo/photo3.jpg"
        artist_id: 23,
        title: 'Bamm'
        description: 'Comic hero punches'
      },
      3: {
        id: 5,
        img_url: "/assets/photo/photo7.jpg"
        artist_id: 11,
        title: 'odd'
        description: 'everything is odd!'
      },
    },
    users: {
      11: {
        id: 11,
        username: "memeLord11",
        name: 'Super Mario'
        email: 'redplumber@nintendo.com'
        profile_url: "https://supermariorun.com/assets/img/hero/hero_chara_mario_update_pc.png"
      },
      11: {
        id: 11,
        username: "betterThanMario",
        name: 'Ultra Luigi'
        email: 'imnotjealous.justbetter@nintendo.com'
        profile_url: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS7qqBTIUWxhjZh2lSXpkeLPZfi8fM53qaFzxjz-cFB257t-f2h"
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    photoForm: ["Photo title cannot be blank"],
    photoForm: ["Photo Description cannot be blank"],
    photoForm: ["Please upload a photo"],
  },
  session: { currentUserId: 24 }
}
</pre>