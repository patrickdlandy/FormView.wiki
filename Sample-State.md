Sample FormView State:
,,,
{

  entities: {
    users: {
      1: {
        id: 1,
        username: "climatewarrior2003",
        authored_form_ids: [1, 2]
      }
      2: {
        id: 2,
        username: "vprakash",
        authored_form_ids: [3]
      }
      3: {
        id: 3,
        username: "ewarren@w4p.org"
      }
    }
    forms: {
      1: {
        id: 1,
        name: "Greta's Climate Survey",
        body: "Please answer the following multiple choice questions:"
        author_id: 1,
        form_element_ids: [1, 2]
      }
      2: {
        id: 2,
        name: "Varshini's Climate Survey",
        body: "Please answer the following multiple choice questions:"
        author_id: 2,
        form_element_ids: [3]
      }
      3: {
        id: 3,
        name: "Dummy Survey",
        body: "Please answer the following multiple choice questions:"
        author_id: 3,
        form_element_ids: []
      }
    }
    elements: {
      1: {
        id: 1,
        title: "On a scale of 1-5, please rate the importance of the climate crisis:",
        form_id: 1,
        body: "1: Not important, 2: Somewhat important, 3: Important, 4: Very Important, 5: Extremely Important",
        order: 1
      }
      2: {
        id: 2,
        title: "On a scale of 1-5, please rate the importance of climate action:",
        form_id: 1,
        body: "1: Not important, 2: Somewhat important, 3: Important, 4: Very Important, 5: Extremely Important",
        order: 2
      }
      3: {
        id: 3,
        title: "Pick your favorite congresswoman:",
        form_id: 1,
        body: "1: Me, 2: AOC, 3: Kirsten Gillibrand, 4: Susan Collins",
        order: 1
      }
    }
  }

}
,,,