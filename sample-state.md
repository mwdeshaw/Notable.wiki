```
  {
      entities: {
          users: {
              1: {
                  id: 1,
                  username: “green_elephant”,
                  email: “green_elephant@example.com”,
                  notebookIds: [1, 2],
                  noteIds: [1, 2, 3]
              },
              2: {
                  id: 2,
                  username: “blue_elephant”,
                  email: “blue_elephant@example.com”,
                  notebookIds: [2, 3],
                  noteIds: [3, 4]
              }
          },
          notebooks: {
              1: {
                  id: 1,
                  title: "MyNotebook",
                  userId: [1],
                  noteIds: [1, 2]
              },
              2: {
                  id: 2,
                  title: "AppAcademyNotes",
                  userIds: [1, 2],
                  noteIds: [3]
              },
              3: {
                  id: 3
                  title: "HowToFullStack",
                  userId: [2],
                  noteId: [4]
              }
          },
          notes: {
              1: {
                  id: 1,
                  title: "To Do List",
                  body: "Finish sample state",
                  notebookId: 1,
                  userId: [1],
                  tagId: [1]
              },
              2: {
                  id: 2,
                  title: "Shopping List",
                  body: "Milk, eggs, cereal",
                  notebookId: 1,
                  userId: [1],
                  tagId: [4]
              },
              3: {
                  id: 3,
                  title: "What is this Ruby?",
                  body: "A programming language",
                  notebookId: 2,
                  userIds: [1, 2],
                  tagIds: [2, 5]
              },
              4: {
                  id: 4,
                  title: "How to Begin,
                  body: "Plan out the schema",
                  notebookId: 3,
                  userId: [2],
                  tagId: [3]
              }
          },
          tags: {
              1: {
                  id: 1,
                  content: "state",
                  noteId: 1
              },
              2: {
                  id: 2,
                  content: "ruby",
                  noteId: 3
              },
              3: {
                  id: 3,
                  content: "schema",
                  noteId: 4
              },
              3: {
                  id: 3,
                  content: "schema",
                  noteId: 4
              },
              4: {
                  id: 4,
                  content: "milk",
                  noteId: 2
              },
              5: {
                  id: 5,
                  content: "rails",
                  noteId: 3
              },
          },
          errors: {
                  login: ["Invalid username or password"],
                  notebookTitle: ["Notebook name is already in use"],
                  },
         session: { currentUserId: 1 }
     }
 }
