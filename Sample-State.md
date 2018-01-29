# Sample State
    { 
       entities: {
          songs: {
            1: {
              id: 1,
              title: 'G-Eazy - Him & I',
              author_id: 2,
              plays: 402,
              likes: 9482,
              reposts: 524,
              description: "Release date: December 2, 2017",
              comments: [
                 2
              ]
            },
            2: {
              id: 2,
              title: 'Alan Walker - Faded',
              author_id: 3,
              plays: 42,
              likes: 57,
              reposts: 21,
              description: "",
              comments: [ 
                 1 
              ]
            }
          },
          users: {
            2: {
              id: 2,
              username: 'G-EAZY',
              img_url: "<image_url>",
              info: "G-EAZY",
              followers: [
                 3              
              ]
            },
            3: {
              id: 3,
              username: "somebody",
              img_url: "someurl",
              info: "somebody",
              followers: [] 
            }
          },
          comments: {
            1: {
             id: 1,
             author_id: 3,
             song_id: 2,
             body: "Love this song!",
             song_timestamp: 0:31,
            },
            2: {
             id: 2,
             author_id: 3,
             song_id: 1,
             body: "Great song!",
             song_timestamp: 0:00,
            }
         }
      }
   }