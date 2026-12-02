# 智客通 部署说明（DEPLOY）

本文档目标：在一台全新的机器上，按顺序执行即可把后端与前端跑起来，并通过健康检查验收。

## 1 环境前提

| 组件 | 版本 | 说明 |
| --- | --- | --- |
| JDK | 1.8.0_202 | Spring Boot 2.7.18 支持的最高为 JDK8 线，禁止 JDK17 |
| Maven | 3.8.8 | 构建后端 |
| MySQL | 8.0.45 | 业务库 |
| Redis | 6.x | 缓存，默认 127.0.0.1:6380（WSL 内实例） |
| Node.js | 18+ | 构建前端 |

## 2 初始化数据库

```bash
mysql -uroot -p < sql/01_schema.sql
mysql -uroot -p < sql/02_data.sql
# 再依次执行增量脚本 03 → 20（新增表结构、索引与默认规则）
```

`02_data.sql` 不可跳过：`admin / 123456` 等可登录账号、默认租户与 SLA 策略都在该脚本中，跳过会登录失败。

Windows PowerShell 不支持 `<` 输入重定向，需交给 cmd 执行，密码用 `MYSQL_PWD` 传递可避免逐次输入：

```powershell
$env:MYSQL_PWD = "你的MySQL密码"
cmd /c "mysql -uroot < sql\01_schema.sql"
cmd /c "mysql -uroot < sql\02_data.sql"
for ($i = 3; $i -le 20; $i++) {
  $f = (Get-ChildItem sql -Filter ('{0:D2}_*.sql' -f $i)).FullName
  cmd /c "mysql -uroot < `"$f`""
}
```

数据库连接参数位于 `src/main/resources/application.yml`，均为 `${环境变量:默认值}` 形式：

```yaml
spring:
  datasource:
    url: jdbc:mysql://${MYSQL_HOST:localhost}:${MYSQL_PORT:3306}/${MYSQL_DB:zhiketong}?useUnicode=true&characterEncoding=utf8&useSSL=false&allowPublicKeyRetrieval=true
    username: ${MYSQL_USERNAME:root}
    password: ${MYSQL_PASSWORD:}
  redis:
    host: ${REDIS_HOST:127.0.0.1}
    port: ${REDIS_PORT:6380}
    password: ${REDIS_PASSWORD:}
    database: ${REDIS_DB:0}
    timeout: 3000ms
```

生产部署必须以环境变量覆盖默认值，配置文件中的默认值仅用于本地开发。

## 3 启动后端

```bash
mvn -DskipTests clean package
java -jar target/zhiketong-server.jar
# 内嵌 Tomcat 启动于 8080
```

如需覆盖连接参数（示例：本机 Redis 为无密码 6379）：

```bash
java -jar target/zhiketong-server.jar --spring.redis.port=6379 --spring.redis.password=
```

注意：Spring Boot 2.7 的配置前缀是 `spring.redis.*`，不是 `spring.data.redis.*`。

## 4 启动前端

```bash
cd frontend
npm ci
npm run build
npm run preview
# Vite preview 监听 0.0.0.0:4173
```

## 5 验证

```bash
curl http://localhost:8080/api/health
```

返回 `status` 为 `UP`，且 `checks.mysql.status` 与 `checks.redis.status` 均为 `UP` 才算部署成功：

```json
{"code":200,"message":"操作成功","data":{"application":"zhiketong-server","version":"1.0.0","status":"UP","checks":{"mysql":{"status":"UP","version":"8.0.45"},"redis":{"status":"UP","ping":"PONG"}}}}
```

浏览器访问 `http://<局域网IP>:4173`，默认账号 `admin / 123456`。

## 6 常见问题

| 现象 | 原因与处理 |
| --- | --- |
| `Unable to connect to 127.0.0.1:6380` | 先 `redis-cli ping` 确认实例；再确认配置前缀为 `spring.redis.*`；端口不符用 `--spring.redis.port` 覆盖 |
| 局域网 IP 访问被拒绝 | preview 需绑定 `0.0.0.0`（`previewOptions.host`），仅监听 127.0.0.1 时只能本机访问 |
| 8080 被占用 | `--server.port=8081` 指定其他端口 |
| 健康检查显示 DEGRADED | WSL 在无进程时会回收发行版导致 Redis 断开，保持一个常驻 WSL 会话或将 Redis 部署到常驻服务器 |
| 中文乱码 | 保持 `server.servlet.encoding` 强制 UTF-8，数据库连接串带 `characterEncoding=utf8` |
