Post# Frontend Routes

Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + `LeftSideBar`
    + `RightSideBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar`, `LeftSideBar`, `RightSideBar` and `Footer`.

+ `/`
  + `Home`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/feed`
  + `PostIndex`
    + `PostIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `PostIndex`
    + `PostIndexItem`
+ `/posts/new`
  + `PostForm`
+ `/posts/:postId`
  + `PostShow`
+ `/posts/:postId/edit`
  + `ChirpForm`
