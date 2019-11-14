Sample FormView State:
```
{

  entities: {
    users: {
      1: {
        id: 1,
        username: "climatewarrior2003",
        authored_form_ids: [1, 2]
      }
    }
    forms: {
      1: {
        id: 1,
        name: "Greta's Climate Survey",
        description: "Please answer the following multiple choice questions:"
        user_id: 1
      }
      2: {
        id: 2,
        name: "Varshini's Climate Survey",
        description: "Please answer the following multiple choice questions:"
        user_id: 1
      }
    options: {}
    elements: {}
    }
    errors: {
      forms: ["Description can't be blank"]
      session: []
      options: []
      elements: []
    }
    session: {
      id: 23
    }
  }

}
```