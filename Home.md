# Welcome to the Watchdog!

_It is authorization manage base on database, through account-role-power._

 - You should migrate the tables to database.
 - Bind routes with operations in power table.
 - Manage the role and account on your website.

> Attention: route in `watchdog_power` Default **method@route** like `GET|HEAD@monitor/table`

> You can use below to custom route:
```
$this->setRoute($custom_route)->check($request, $account_id)
```

# 欢迎使用 Watchdog！

_这是一套基于数据库的 用户-角色-权限 管理插件。_

 - 请先将迁移数据表.
 - 绑定路由到权限表中.
 - 在站点中管理角色和用户.

> 请注意: `watchdog_power` 中的 route 默认为 **method@route** 格式, 例如 `GET|HEAD@monitor/table`

> 你可以使用下列方式自定义 route :
```
$this->setRoute($custom_route)->check($request, $account_id)
```
