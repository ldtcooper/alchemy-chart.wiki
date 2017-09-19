# Sample State
```javascript
{
  entities: {
    // for dataset view
    datasets: {
      1: {
        id: 1,
        name: "US GDP 1900-2000",
        type: "CSV"
      },
      2: {
        id: 2,
        name: "Bitcoin prices in 2013",
        type: "JSON"
      }
    }
    // for chart view
    charts: {
      1: {
        id: 1,
        name: "Bitcoin prices",
        type: "line",
        creator: "ldtcooper"
      },
      2: {
        id: 2,
        name: "US GDP",
        type: "line",
        creator: "ldtcooper"
      }
      3: {
        id: 3,
        name: "Shares of US Budget - 2015",
        type: "circle",
        creator: "BudgetMan123"
      }
    }
    usersSearchResults: {
      'ldtcooper': {
        id: 1,
        username: 'ldtcooper'
      },
      'BudgetMan123': {
        id: 2,
        username: 'BudgetMan123'
      },
      'other_user': {
        id: 3,
        username: 'other_user'
      }
    }
    // for chart viewing or editing
    current_chart: {
      id: 2,
      title: "US GDP"
      data: "a potentially very long TSV, CSV, or JSON string",
      type: "circle",
      sort: "x-axis-asc"
    }
  }
  ui: {
    loading: true/false
  }
  errors: {
    login: ["Incorrect username or password"],
    dataUpload: ["Invalid data type"],
    chartCreate: ["Chart name cannot be blank"]
  }
  session: {
    currentUser: {
      id: 1,
      username: "ldtcooper"
    }
  }
}
```
