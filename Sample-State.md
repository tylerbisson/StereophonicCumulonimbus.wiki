`{
  entities: {
    users: {
      1: {
        id: 1,
        username: "simply-t",
        image_url: "t_at_the_beech.jpg",
        location: "New Haven, CT"
      },
      2: {
        id: 2,
        username: "big-O",
        image_url: "thebigness.jpg",
        location: "Coney Island, IN",
      },
      3: {
        id: 3,
        username: "j-boolean",
        image_url: "julien_walking.jpg",
        location: "Eggsland, VT",
      }
    },
    tracks: {
      1: {
        id: 1,
        user_id: 2,
        title: "A Complex Mood (time on me mind)",
        description: "Homage to kermit the frog.",
        tags: "acoustic",
        image_url: "cgi_clock_with_legs.jpg",  
      },
      2: {
        id: 2,
        user_id: 1,
        title: "Simply Having A Wonderful Christmas Time (190 BPM Mixxx)",
        description: null,
        tags: "gabber",
        image_url: "creche.jpg",  
      }
      3: {
        id: 3,
        user_id: 3,
        title: "oh?",
        description: "oh?",
        tags: "rap", "slam-poetry",
        image_url: "bewildered_look.jpg",  
      }
    }
    comments: {
      1: {
        id: 1,
        user_id: 3,
        track_id: 2,  
        body: ":..)",
        parent_comment_id: null,
      },
      2: {
        id: 2,
        user_id: 1,
        track_id: 1,  
        body: "this is deep bro",
        parent_comment_id: null,
      }
    }
  },
  ui: {
    loading: false,
  },
  errors: {
    login: ["Incorrect username or password"],
    recordingCreation: ["Recording must have title"],
    commentCreation: ["Comment must have body"],
  },
  session: { currentUserId: 1 }
}`