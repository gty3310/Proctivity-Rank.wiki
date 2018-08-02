# Sample State
```javascript

let state = {
  entities: {
    Ideas: {
      by_id: {

        1: {
          id: 1,
          name: "Idea 1 name",
          headline: "Idea 1 headline",
          image_url: "image_url",
          author_id: 11,
          topics: [topic1Id, topic2Id, ...],
          upvote_count: 10,
          comment_count: 10,
          current_user_upvoted: false,
          website_url: "www.example.com",
          created_at: 'date-time'

        },

        2: {
          id: 2,
          name: "Idea 2 name",
          headline: "Idea 2 headline",
          image_url: "image_url",
          author_id: 17,
          topics: [topic1Id, topic2Id, ...],
          upvote_count: 1000,
          comment_count: 200,
          current_user_upvoted: false,
          website_url: "www.example.com",
          created_at: 'date-time'

        }
      },

      all_ids: [1,2,...]
      },

      topics: {
        by_id: {

          1: {
            id: 1,
            title: "tech"
          },

          2: {
            id: 2,
            title: "drones"
          }
        },
        all_ids: [1,2,...]
    }

    comments: {
      by_id: {

        1: {
          id: 1,
          body: "Comment 1 body",
          comment_parent: { commentobj },
          IdeaId: IdeaId
          user: { userobj },
          likes: 165,
          link_url: "link_url",
          author_is_maker: true/false

        }
        2: {
          id: 2,
          body: "comment 2 body"
          ...
        }
      },
      all_ids: [1,2,...]
      },

      user: {
        id: 17,
        username: 'username',
        headline: 'three word phrase',
        upvotes: [post1Id, post2Id, ...],
        submitted: [post17Id, post19Id, ...],
        made_Ideas: [Ideas50Id, ...],
        topics: [...topicIds],
      }

      reviews: {
        by_id: {

          1: {
            id: 1
            body: "Review one",
            ...
          }
        },
        all_ids: [1,2,...]
    },

    search: {
      search_term: "mac apps",
      user_results: [...userIds],
      Idea_results: [...IdeaIds],
    }
  },

  ui: {
    loading: true/false,
    current_Idea: 2,
    current_topic: 3,
    current_user: 17
  },

  session: {
    user: {
      name: "current user name",
      image_url: "image_url"
    }
  },

  errors: {
    session: ['must be logged in to see form'],
    new_Idea_form: ['post name can\'t be blank'],
    new_comment_form: ['comment can\'t be blank']
  }
};

```
