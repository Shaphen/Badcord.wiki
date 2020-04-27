```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "masterchef",
        img_url: "https://raw.githubusercontent.com/Shaphen/Badcord/master/app/assets/images/logos/git_versions/profile.png",
        server_ids: [1]
      },
      2: {
        id: 2,
        username: "u1tic00ki3s",
        img_url: "https://raw.githubusercontent.com/Shaphen/Badcord/master/app/assets/images/logos/git_versions/name_bottom.png"
      },
      3: {
        id: 3,
        username: "tsuderezan",
        img_url: "https://raw.githubusercontent.com/Shaphen/Badcord/master/app/assets/images/logos/git_versions/name_right.png",
        server_ids: [2]
      }
    },
    servers: {
      1: {
        id: 1,
        name: "Extra Thicc Trashbags",
        owner_id: 2,
        member_ids: [1, 3],
        channel_ids: [1, 2]
      },
      2: {
        id: 2,
        name: "Obama Sama Lama",
        owner_id: 2,
        member_ids: [1, 2, 3],
        channel_ids: [3]
      }
    },
    channels: {
      1: {
        id: 1,
        name: "general",
        server_id: 1
      },
      2: {
        id: 1,
        name: "costco dealz",
        server_id: 2
      },
      3: {
        id: 1,
        name: "secret cave goats",
        server_id: 3
      }
    }.
    channelMessages: {
      1: {
        id: 1,
        body: "Yo where do I find the tsudere? They left their dignity back there should I hold it for them?",
        author_id: 3,
        channel_id: 1
      },
      2: {
        id: 1,
        body: "I can't find toilet paper anywhere its crazy!",
        author_id: 1,
        channel_id: 2
      },
    },
    privateMessages: {
      1: {
        id: 1,
        body: "Hey we gotta talk about the whole obama thing this is getting out of hand",
        sender_id: 2,
        receiver_id: 3
      },
      2: {
        id: 2,
        body: "Nobody asked you cookie addict",
        sender_id: 3,
        receiver_id: 2
      },
      3: {
        id: 3,
        body: "Wait! Don't leave :c",
        sender_id: 3,
        receiver_id: 2
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid username or password"],
    messages: ["body cannot be blank"],
    servers: ["server name cannot be blank"]
  },
  session: { currentUser: 17 }
}