```js
{
  entities: {
    users: {
      1: {
        id: 1,
        display_name: "hermione",
        full_name: "Hermione Granger"
        title: "Student"
        email: "hermionegranger@gmail.com"
      },
      2: {
        id: 2,
        display_name: "snape",
        full_name: "Severus Snape"
        title: "Professor of Potions"
        email: "severussnape@gmail.com"
      },
      3: {
        id: 3,
        display_name: "dumbledore",
        full_name: "Albus Percival Wulfric Brian Dumbledore"
        title: "Headmaster"
        email: "dumbledore@gmail.com"
      }
    },
    workspaces: {
      1: {
        id: 1,
        name: "Hogwarts",
        ownerId: 3
      },
      2: {
        id: 2,
        name: "Muggle World",
        ownerId: 1
      }
    },
    workspaceSubscriptions: {
      1: {
        id: 1,
        userId: 1,
        workspaceId: 1
      },
      2: {
        id: 2,
        userId: 2,
        workspaceId: 1
      },
      3: {
        id: 3,
        userId: 3,
        workspaceId: 1
      },
      4: {
        id: 4,
        userId: 1,
        workspaceId: 2
      },
      5: {
        id: 5,
        userId: 2,
        workspaceId: 2
      }
      6: {
        id: 6,
        userId: 3,
        workspaceId: 2
      }
    },
    messages: {
      1: {
	id: 1,
	authorId: 1,
	content: “Are you sure that’s a real spell? Well, it’s not very good, is it?”
        messageableType: "directMessage",
        messageableId: 1
	},
      2: {
	id: 2,
	authorId: 2,
	content: "Obviously...",
        messageableType: "directMessage",
        messageableId: 1
      },
      3: {
        id: 3,
	authorId: 3,
	content: "Alas! Earwax",
        messageableType: "channel",
        messageableId: 1
      }
    },
    directMessages: {
      1: {
	id: 1,
	workspaceId: 1
      },
      2: {
	id: 2,
	workspaceId: 1
      }
    },
    directMessageSubscriptions: {
      1: {
        id: 1,
        userId: 1,
        directMessageId: 1
      },
      2: {
        id: 2,
        userId: 2,
        directMessageId: 1
      },
      3: {
        id: 3,
        userId: 1,
        directMessageId: 2
      },
      4: {
        id: 4,
        userId: 2,
        directMessageId: 2
      },
      5: {
        id: 5,
        userId: 3,
        directMessageId: 2
      },
    },
    channels: {
      1: {
        id: 1,
        name: "potions-class",
        ownerId: 2,
        workspaceId: 1,
        description: "Learn how to bottle fame, brew glory, and even stopper death"
      }
    },
    channelSubscriptions: {
      1: {
        id: 1,
        userId: 1,
        channelId: 1
      },
      2: {
        id: 2,
        userId: 2,
        channelId: 1
      },
      3: {
        id: 3,
        userId: 3,
        channelId: 1
      },
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 1 }
}
```