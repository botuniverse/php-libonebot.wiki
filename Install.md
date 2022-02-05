LibOB 并非一个完整的项目或框架，而是作为一个库提供，你可以自由地选择以各种方式使用它，包括直接下载引入，通过包管理器引入等。
在开始之前，请确保你已经配置好了 PHP 开发环境及相关依赖：
- PHP >= 7.2
- JSON PHP 扩展
- PDO PHP 扩展（用以操作内部 SQLite 数据库，可选）

如果你希望使用 Swoole 作为驱动，你还需要安装 Swoole PHP 扩展，或者你也可以使用 Workerman。

使用 Composer 引入 LibOB 非常简单，只需要执行 `composer require onebot/libonebot` 即可。

_什么？都2022了你还没用上 Composer ？我的天哪。_