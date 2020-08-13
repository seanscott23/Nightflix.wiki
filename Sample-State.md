```{
  entities: {
    videos: {
      1: {
        id: 1,
        title: "Transformers",
        description: 'Giant robots fighting to survive with humanity at stake',
        genre: action,
        director_id: 1,
      },
      2: {
        id: 2,
        title: "Sleepless in Seattle",
        description: 'Romantic movie with tom hanks',
        genre: romance,
        director_id: 2,
      },
      3: {
        id: 3,
        title: "Good will hunting",
        description: 'Will Hunting (Matt Damon) has a genius-level IQ but chooses to work as a janitor at MIT. When he solves a difficult graduate-level math problem, his talents are discovered by Professor Gerald Lambeau (Stellan Skarsgard), who decides to help the misguided youth reach his potential.',
        genre: drama,
        director_id: 3,
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
      },
      25: {
        id: 25,
        username: "blue_toucan",
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}```