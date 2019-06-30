```
  {
      entities: {
          users: {
              1: {
                  id: 1,
                  username: “green_elephant”,
                  email: “green_elephant@example.com”,
              },
              2: {
                  id: 2,
                  username: “blue_elephant”,
                  email: “blue_elephant@example.com”,
              }
          },
          notebooks: {
              1: {
                  id: 1,
                  title: "MyNotebook",
                  authorId: 1,
                  collaboratorIds: [1],
                  noteIds: [1, 2]
              },
              2: {
                  id: 2,
                  title: "AppAcademyNotes",
                  authorId: 1,
                  collaboratorIds: [1, 2],
                  noteIds: [3]
              },
              3: {
                  id: 3
                  title: "HowToFullStack",
                  authorId: 2,
                  collaboratorIds: [2],
                  noteIds: [4]
              }
          },
          notes: {
              1: {
                  id: 1,
                  title: "To Do List",
                  body: "Finish sample state",
                  notebookId: 1,
                  lastUpdatedById: 1,
                  tagIds: [1]
              },
              2: {
                  id: 2,
                  title: "Shopping List",
                  body: "Milk, eggs, cereal",
                  notebookId: 1,
                  lastUpdatedById: 2,
                  tagIds: [4]
              },
              3: {
                  id: 3,
                  title: "What is this Ruby?",
                  body: "A programming language",
                  notebookId: 2,
                  lastUpdatedById: 1,
                  tagIds: [2, 5]
              },
              4: {
                  id: 4,
                  title: "How to Begin,
                  body: "Plan out the schema",
                  notebookId: 3,
                  lastUpdatedById: 2,
                  tagIds: [3]
              }
          },
          tags: {
              1: {
                  id: 1,
                  name: "state",
                  noteIds: [1]
              },
              2: {
                  id: 2,
                  name: "ruby",
                  noteIds: [3, 4]
              },
              3: {
                  id: 3,
                  name: "schema",
                  noteIds: [4]
              },
              4: {
                  id: 4,
                  name: "milk",
                  noteIds: [2]
              },
              5: {
                  id: 5,
                  name: "rails",
                  noteIds: [3, 4]
              },
          },
          errors: {
                  login: ["Invalid email and/or password"],
                  notebookTitle: ["Notebook name is already in use"],
                  notFound: ["Search matches no notes"],
                  },
         session: { currentUserId: 1 }
     }
 }
