```ruby
{
  entities: {
    notes: {
      1: {
        id: 1,
        user_id: 7,
        body: "String",
        name: "First Note"
        tags: [1,4,6] #Array of tag_ids
      }
    }
    users: {
      5: {
        id: 5,
        name: "Lifazul Tonmoy"
      }
    }
    notebooks: {
      8: {
        id: 8,
        user_id: 3,
        name: "First Notebook"
      }
    }
    favorites: {
      3: {
        id: 3,
        user_id: 6,
        note_id, 3
      }
    }
  }
}
```