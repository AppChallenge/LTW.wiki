API Doc & Playground
http://iratao-pretzel.daoapp.io/explorer/
* Sign Up/Login

  `parameter: email, password`
* Sign out
* 读取user profile
* feeds

  `第一个版本，我们可以只读取brownbag的信息，所以这个应该是读取所有的brownbag的概要信息`

  `parameter: user id，根据用户信息读取用户是否已注册/关注brownbag`
* 获取某个brownbag的详细信息

  `parameter: brownbag id`

  `GET /board-brownbags/get-brownbag-by-id`
* 获取所有brownbag
  `GET /board-brownbags/list-brownbags`
* 注册某个brownbag

  `parameter: brownbag id`

  `POST /brownbag-registrations/registe-brownbags`

* 关注某个brownbag

  `parameter: brownbag id`

  `POST /brownbag-registrations/follow-brownbags`

* 取消注册某个brownbag

  `parameter: brownbag id`

  `POST /brownbag-registrations/deregister-brownbags`

* 读取某个brownbag的评论

  `parameter: brownbag id`

  `POST /brownbag-discussions/get-brownbag-discussions`