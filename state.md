```javascript
{
	entities: {
            users: {
                    7: {
                       id: 7,
                       name: "John Doe",
                       accountId: 10
                        }
                      },
            accounts: {
                    10: {
                       id: 10,
                       email: "john_doe@yahoo.com"
                        }
                      },
            myLists: {
                    7: {
                       userId: 7
                        }
                      },
            castings: {
                    8: {
                       id: 8,
                       movieId: 1,
                       actorId: 5,
                        }
                      },
             actors: {
                    5: {
                       id: 5,
                       name: "Brad Pitt"
                        },
                    3: {
                       id: 3,
                       name: "Ashton Kutcher"
                        }
                      },
           tv_shows: {
                    4: {
                       id: 4,
                       year: 2005,
                       creatorId: 12,
                       title: "That 70's show",
                       rating: "TV-14"
                        }
                      },            
             episodes: {
                    10: {
                       id: 10,
                       seasonsId: 2,
                       title: "Red's birthday",
                        }
                      },
             seasons: {
                    2: {
                       id: 2,
                       tvShowId: 4,
                        }
                      },
            movies: {
                   1: {
                       id: 1,
                       year: 1995,
                       directorId: 3,
                       title: "Se7en",
                       rating: "R"
                       }
                    },
             genres: {
                    2: {
                       id: 2,
                       type: "thriller"
                        }
                      },
             likes: {
                    7: {
                       likerId: 7,
                       movieId: 1,
                       tvShowId: 4
                        }
                      },         
	},
	session: {
		currentUserId: 7
	},
	errors: {
		login: ["Incorrect email/password combination"]
	}
}
```
