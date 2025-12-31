1. AT模式，代码侵入少，性能消耗较大
* 写隔离无问题
* 读隔离，默认只到读未提交，一般是需要读已提交，需要使用select for update

执行过程
* 解析语句
* 查前镜像，表要有主键，方便定位
* 执行语句
* 根据主键，查后镜像，方便回滚
* 前后镜像，xid，sql相关记录UNDO_LOG表
* 向TC注册，并拿全局锁
* 提交业务事务和UNDO_LOG
2. TCC模式，业务上需要写三个方法
try, commit, cancel
* 具体实现一个接口，prepare, commit, rollack，在prepare上标注@TwoPhaseTrasaction，在参数上标@BusinessActionContextParameter，在上下文中传递参数，取的时候用context.get(key)
3. 可以开启fence，保护cacel比try早来