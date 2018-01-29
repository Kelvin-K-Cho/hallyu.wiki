```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "momo@twice.kpop",
        name: "momo",
        gender: "female",
        birth_year: 1996,
        postal_code: 00000,
        image_url: "https://i.imgur.com/1kEhOLg.jpg"
      },
      2: {
        id: 2,
        email: "sana@twice.kpop",
        name: "sana",
        gender: "female",
        birth_year: 1996,
        postal_code: 00000,
        image_url: "https://i.imgur.com/lMixsWT.jpg"
      },
      3: {
        id: 3,
        email: "mina@twice.kpop",
        name: "mina",
        gender: "female",
        birth_year: 1997,
        postal_code: 00000, 
        image_url: "https://i.imgur.com/bNVYk7J.jpg"  
      }
    },
    stations: {
      1: {
        id: 1,
        name: "twice",
        description: "n/a",
        image_url: https://i.imgur.com/fxWXKRi.jpg
        user_id: [1,2,3]
      },
      2: {
        id: 2,
        name: "gfriend",
        description: "n/a",
        image_url: https://i.imgur.com/pASCUFP.jpg
        user_id: [1,2]
      },
    },
    bands: {
      1: {
        id: 1,
        name: "twice",
        description: "n/a",
        image_url: https://i.imgur.com/fxWXKRi.jpg
      },
      2: {
        id: 2,
        name: "gfriend",
        description: "n/a",
        image_url: https://i.imgur.com/pASCUFP.jpg
      }
    },
    albums: {
      1: {
        id: 1,
        name: "Page Two",
        release_year: 2016,
        image_url: "http://i.imgur.com/4yBxXZH.jpg"
        band_id: 1
      },
      2: {
        id: 2,
        name: "Twicecoaster: Lane 1",
        release_year: 2016,
        image_url: "https://www.allkpop.com/upload/2016/10/af_org/twice_1477605131_af_org.jpg"
        band_id: 1
      },
      3: {
        id: 3,
        name: "LOL",
        release_year: 2016,
        image_url: "https://www.allkpop.com/upload/2016/07/af_org/g-friend_1467613100_af_org.jpg"
        band_id: 2
      }
    },
    tracks: {
      1: {
        id: 1,
        name: "Cheer Up",
        lyrics: "n/a",
        ord: 1,
        image_url: "https://0.soompi.io/wp-content/uploads/2016/04/05035930/twice-cheer-up-all.jpg"
        album_id: 1
      },
      2: {
        id: 2,
        name: "TT",
        lyrics: "n/a",
        ord: 1,
        image_url: "http://channel-korea.com/wp-content/uploads/2017/07/TWICETT.jpg"
        album_id: 2
      },
      3: {
        id: 3,
        name: "1 to 10",
        lyrics: "n/a",
        ord: 2,
        image_url: "https://www.sbs.com.au/popasia/sites/sbs.com.au.popasia/files/twice-8.jpg"
        album_id: 2
      },
      4: {
        id: 4,
        name: "Navillera",
        lyrics: "n/a",
        ord: 3,
        image_url: "https://0.soompi.io/wp-content/uploads/2016/07/05070117/gfriend1.png"
        album_id: 3
      },
    },
  }
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    stationForm: ["Station name cannot be blank"],
  },
  session: {
    id: 1,
    username: "hallyu",
    img_url: "http://dimg.donga.com/egc/CDB/ENGLISH/Article/14/95/40/57/1495405729191.jpg"
  }
}
```




{
  entities: {
  
    users: {
      1: {
        id: 1
        username: "momo",
        img_url: "http://someimg.com",
      }
      2: {
        id: 2
        username: "sana",
        img_url: "http://someimg.com",
      }
      3: {
        id: 3
        username: "mina",
        img_url: "http://someimg.com",
      }
    }

    stations: {
      1: {
        id: 1,
        name: twice
        tags: [twice, gfriend]
      }
    }

    bands: {
      1: {
        id: 1,
        name: twice
        albums: [twice begins, twicetagram]
      }
    }

    albums: {
      1: {
        id: 1,
        name: twicetagram
        songs: [likey, something else]
      }
    }

    
  }
}