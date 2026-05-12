# 种子经验库 — 通用最佳实践

以下 22 条经验为新项目提供即时的"资深工程师警惕心"。

## 初始化方法

首次使用 `project-lessons` Skill 时，Agent 说"初始化种子经验"，Agent 会：

### 自动检测存储后端并导入

1. **如果知识图谱可用**（Memory MCP 或类似）：调用知识图谱写入工具逐批导入，每条经验为一个 entity
2. **如果仅文件可用**：在项目根目录创建 `.lessons/lessons/` 目录，将每条经验写入独立的 JSON 文件，并生成 `index.json`

### 手动导入（文件模式）

```bash
mkdir -p .lessons/lessons
# 将本文件中的每条经验按 id 拆分为独立的 JSON 文件
```

---

## 经验列表

---

## SEED-001: 空指针/空引用检查

- **tag**: `#null-pointer #error-handling`
- **domain**: `global`
- **symptom**: 运行时 panic / NPE，对象未初始化即使用
- **root**: 函数返回值（特别是 error）未被检查
- **fix**: 在使用返回值前先检查 error/nil
- **anti_code**:
```go
user, _ := db.QueryRow("SELECT * FROM users WHERE id = ?", id)
fmt.Println(user.Name)
```
- **pos_code**:
```go
user, err := db.QueryRow("SELECT * FROM users WHERE id = ?", id)
if err != nil {
    return fmt.Errorf("query user: %w", err)
}
fmt.Println(user.Name)
```
- **confidence**: `0.95`
- **harden_status**: `pending`
- **harden_rule**: `lint:errcheck`

---

## SEED-002: 浮点数比较

- **tag**: `#float #comparison #bug`
- **domain**: `global`
- **symptom**: 浮点数 `==` 比较行为不确定
- **root**: IEEE 754 精度问题，0.1 + 0.2 != 0.3
- **fix**: 使用 epsilon 容差比较
- **anti_code**:
```python
if a + b == 0.3:
    process()
```
- **pos_code**:
```python
if abs((a + b) - 0.3) < 1e-9:
    process()
```
- **confidence**: `0.9`
- **harden_status**: `pending`
- **harden_rule**: `lint:flake8`

---

## SEED-003: SQL 注入

- **tag**: `#security #sql-injection`
- **domain**: `global`
- **symptom**: 用户输入直接拼接到 SQL 语句
- **root**: 字符串拼接 SQL，未使用参数化查询
- **fix**: 始终使用参数化查询 / ORM
- **anti_code**:
```python
cursor.execute(f"SELECT * FROM users WHERE name = '{user_input}'")
```
- **pos_code**:
```python
cursor.execute("SELECT * FROM users WHERE name = ?", (user_input,))
```
- **confidence**: `1.0`
- **harden_status**: `pending`
- **harden_rule**: `lint:bandit`

---

## SEED-004: 未关闭资源

- **tag**: `#resource-leak #file #connection`
- **domain**: `global`
- **symptom**: 内存泄漏 / 文件描述符耗尽
- **root**: 打开文件/连接后未 defer close
- **fix**: 打开后立即 defer close
- **anti_code**:
```go
f, _ := os.Open("data.txt")
data, _ := io.ReadAll(f)
return data
```
- **pos_code**:
```go
f, err := os.Open("data.txt")
if err != nil {
    return nil, err
}
defer f.Close()
data, err := io.ReadAll(f)
return data, err
```
- **confidence**: `0.95`
- **harden_status**: `pending`
- **harden_rule**: `lint:bodyclose`

---

## SEED-005: 并发 map 读写

- **tag**: `#concurrency #golang #race`
- **domain**: `global`
- **symptom**: `fatal error: concurrent map writes`
- **root**: 多个 goroutine 同时读写同一个 map 无锁
- **fix**: 使用 sync.Mutex 或 sync.Map
- **anti_code**:
```go
m := make(map[string]int)
go func() { m["a"] = 1 }()
go func() { m["b"] = 2 }()
```
- **pos_code**:
```go
var mu sync.Mutex
m := make(map[string]int)
go func() { mu.Lock(); m["a"] = 1; mu.Unlock() }()
go func() { mu.Lock(); m["b"] = 2; mu.Unlock() }()
```
- **confidence**: `0.9`
- **harden_status**: `pending`
- **harden_rule**: `lint:W1084`

---

## SEED-006: 错误吞没

- **tag**: `#error-handling #silent-failure`
- **domain**: `global`
- **symptom**: 操作失败但无任何日志/返回
- **root**: 用 `_` 忽略 error 或 catch 后空处理
- **fix**: 始终记录错误并向上传播（或明确处理）
- **anti_code**:
```javascript
try {
  await fetch('/api/data')
} catch (e) {}
```
- **pos_code**:
```javascript
try {
  const res = await fetch('/api/data')
  if (!res.ok) throw new Error(`HTTP ${res.status}`)
} catch (e) {
  console.error('Failed to fetch data:', e)
  throw e
}
```
- **confidence**: `0.95`
- **harden_status**: `pending`
- **harden_rule**: `lint:no-empty`

---

## SEED-007: API 响应的竞态条件

- **tag**: `#frontend #race-condition #react`
- **domain**: `global`
- **symptom**: 快速切换页面时旧请求覆盖新数据
- **root**: 未取消已发出的异步请求
- **fix**: 使用 AbortController 或 useEffect cleanup
- **anti_code**:
```javascript
useEffect(() => {
  fetch(`/api/user/${id}`).then(r => r.json()).then(setUser)
}, [id])
```
- **pos_code**:
```javascript
useEffect(() => {
  const controller = new AbortController()
  fetch(`/api/user/${id}`, { signal: controller.signal })
    .then(r => r.json())
    .then(setUser)
    .catch(e => { if (e.name !== 'AbortError') throw e })
  return () => controller.abort()
}, [id])
```
- **confidence**: `0.85`
- **harden_status**: `none`

---

## SEED-008: 硬编码密钥

- **tag**: `#security #secret #credentials`
- **domain**: `global`
- **symptom**: API key 或密码直接写在代码中
- **root**: 开发便利，忘记提取到环境变量
- **fix**: 使用环境变量或配置管理服务
- **anti_code**:
```python
API_KEY = "sk-abc123xyz"
```
- **pos_code**:
```python
import os
API_KEY = os.environ.get("API_KEY")
if not API_KEY:
    raise ValueError("API_KEY environment variable required")
```
- **confidence**: `1.0`
- **harden_status**: `pending`
- **harden_rule**: `lint:detect-secrets`

---

## SEED-009: 未检查 slice/map 边界

- **tag**: `#out-of-bounds #panic`
- **domain**: `global`
- **symptom**: index out of range panic
- **root**: 假设 slice/map 非空，直接索引访问
- **fix**: 访问前检查 len > 0
- **anti_code**:
```go
first := items[0]
```
- **pos_code**:
```go
if len(items) == 0 {
    return errors.New("items is empty")
}
first := items[0]
```
- **confidence**: `0.9`
- **harden_status**: `none`

---

## SEED-010: 循环中的闭包陷阱

- **tag**: `#closure #loop #javascript #golang`
- **domain**: `global`
- **symptom**: 循环中创建的闭包/goroutine 都引用同一个变量
- **root**: 循环变量地址不变，闭包捕获的是引用
- **fix**: 在循环体内拷贝变量
- **anti_code**:
```go
for _, item := range items {
    go func() { process(item) }()
}
```
- **pos_code**:
```go
for _, item := range items {
    item := item  // 拷贝
    go func() { process(item) }()
}
```
- **confidence**: `0.85`
- **harden_status**: `pending`
- **harden_rule**: `lint:loopclosure`

---

## SEED-011: 数据库 N+1 查询

- **tag**: `#performance #database #orm`
- **domain**: `global`
- **symptom**: 列表页响应极慢，每个元素单独查一次 DB
- **root**: 先查列表，再遍历每一项查关联数据
- **fix**: 使用 JOIN 或预加载（eager loading）
- **anti_code**:
```python
users = User.query.all()
for user in users:
    print(user.profile.bio)  # 每个 user 额外一次查询
```
- **pos_code**:
```python
users = User.query.options(joinedload(User.profile)).all()
for user in users:
    print(user.profile.bio)  # 一次查询全部
```
- **confidence**: `0.9`
- **harden_status**: `none`

---

## SEED-012: XSS 跨站脚本

- **tag**: `#security #xss #frontend`
- **domain**: `global`
- **symptom**: 用户输入作为 HTML 直接渲染
- **root**: 使用 dangerouslySetInnerHTML 或 innerHTML
- **fix**: 始终对用户输入做 HTML 转义
- **anti_code**:
```javascript
element.innerHTML = userInput
```
- **pos_code**:
```javascript
element.textContent = userInput
// 或使用 DOMPurify
element.innerHTML = DOMPurify.sanitize(userInput)
```
- **confidence**: `1.0`
- **harden_status**: `pending`
- **harden_rule**: `lint:eslint-no-unsanitized`

---

## SEED-013: 时间比较

- **tag**: `#timezone #datetime #bug`
- **domain**: `global`
- **symptom**: 跨时区时间比较错误、DST 问题
- **root**: 使用本地时间字符串比较，忽略时区
- **fix**: 所有时间存储用 UTC，显示时转换
- **anti_code**:
```python
if created_at < "2025-01-01":
    archive()
```
- **pos_code**:
```python
from datetime import datetime, timezone
cutoff = datetime(2025, 1, 1, tzinfo=timezone.utc)
if created_at < cutoff:
    archive()
```
- **confidence**: `0.85`
- **harden_status**: `none`

---

## SEED-014: 密码明文存储

- **tag**: `#security #password #crypto`
- **domain**: `global`
- **symptom**: 数据库泄露后用户密码直接暴露
- **root**: 密码未哈希（或使用弱哈希如 MD5）
- **fix**: 使用 bcrypt/argon2 哈希密码
- **anti_code**:
```python
user.password = request.form['password']
```
- **pos_code**:
```python
import bcrypt
user.password_hash = bcrypt.hashpw(
    request.form['password'].encode(),
    bcrypt.gensalt()
)
```
- **confidence**: `1.0`
- **harden_status**: `pending`
- **harden_rule**: `lint:bandit`

---

## SEED-015: JSON 解析未检查

- **tag**: `#json #parsing #error-handling`
- **domain**: `global`
- **symptom**: 解析外部 JSON 后字段为空/零值，逻辑静默失败
- **root**: 未检查 JSON 解析错误或字段存在性
- **fix**: 解析后验证关键字段
- **anti_code**:
```typescript
const data = JSON.parse(response)
process(data.userId)
```
- **pos_code**:
```typescript
const data = JSON.parse(response)
if (!data.userId) {
    throw new Error('Missing required field: userId')
}
process(data.userId)
```
- **confidence**: `0.9`
- **harden_status**: `none`

---

## SEED-016: 正则表达式灾难性回溯 (ReDoS)

- **tag**: `#security #regex #performance`
- **domain**: `global`
- **symptom**: 特定输入导致 CPU 100%，服务无响应
- **root**: 正则包含嵌套量词 (如 `(a+)+`)
- **fix**: 简化正则或设置超时限制
- **anti_code**:
```javascript
/(a+)+b/.test(userInput)  // 恶意输入可卡死
```
- **pos_code**:
```javascript
// 使用线性时间的正则，避免嵌套量词
/a+b/.test(userInput.slice(0, 100))  // 限制长度
```
- **confidence**: `0.8`
- **harden_status**: `none`

---

## SEED-017: 测试依赖执行顺序

- **tag**: `#testing #isolation #flake`
- **domain**: `global`
- **symptom**: 测试单独跑通过，一起跑失败（或相反）
- **root**: 测试间共享可变状态，依赖执行顺序
- **fix**: 每个测试独立 setup/teardown，不共享状态
- **anti_code**:
```python
user = None  # 模块级共享状态
def test_create():
    global user
    user = create_user()
def test_update():
    user.name = "new"  # 依赖 test_create 先执行
```
- **pos_code**:
```python
def test_create():
    user = create_user()
    assert user.id is not None

def test_update():
    user = create_user()  # 独立创建
    user.name = "new"
```
- **confidence**: `0.9`
- **harden_status**: `none`

---

## SEED-018: 环境变量缺失

- **tag**: `#config #startup #devops`
- **domain**: `global`
- **symptom**: 部署后服务启动失败，错误信息模糊
- **root**: 缺少必需的环境变量未在启动时检查
- **fix**: 启动时集中校验所有必需环境变量
- **anti_code**:
```go
db := sql.Open("postgres", os.Getenv("DATABASE_URL"))
// DATABASE_URL 为空时，此处 panic 或静默失败
```
- **pos_code**:
```go
func mustEnv(key string) string {
    v := os.Getenv(key)
    if v == "" {
        log.Fatalf("required env %s not set", key)
    }
    return v
}
db := sql.Open("postgres", mustEnv("DATABASE_URL"))
```
- **confidence**: `0.85`
- **harden_status**: `none`

---

## SEED-019: Promise 无 catch

- **tag**: `#javascript #async #unhandled-rejection`
- **domain**: `global`
- **symptom**: UnhandledPromiseRejection，进程可能崩溃
- **root**: async 调用未 catch 或 await
- **fix**: 每个 Promise 必须有 .catch 或在 async 中被 try/catch
- **anti_code**:
```javascript
fetchData()  // 返回 Promise，未被处理
renderPage()
```
- **pos_code**:
```javascript
fetchData().catch(err => {
    console.error('fetchData failed:', err)
    showErrorToast('Failed to load data')
})
await renderPage()
```
- **confidence**: `0.9`
- **harden_status**: `pending`
- **harden_rule**: `lint:no-floating-promises`

---

## SEED-020: 日志泄露敏感信息

- **tag**: `#security #logging #privacy`
- **domain**: `global`
- **symptom**: 日志中包含密码、token、信用卡号
- **root**: 打印请求/响应时未脱敏
- **fix**: 日志中间件自动脱敏敏感字段
- **anti_code**:
```javascript
console.log('Request body:', req.body)  // 可能含密码
```
- **pos_code**:
```javascript
const safe = { ...req.body }
delete safe.password; delete safe.token
console.log('Request body:', safe)
```
- **confidence**: `0.95`
- **harden_status**: `none`

---

## SEED-021: 文件上传无校验

- **tag**: `#security #upload #validation`
- **domain**: `global`
- **symptom**: 攻击者上传 webshell 或其他恶意文件
- **root**: 未校验文件类型、大小、内容
- **fix**: 校验文件类型魔数、限制大小、扫描内容
- **anti_code**:
```python
file.save(f"/uploads/{file.filename}")
```
- **pos_code**:
```python
ALLOWED = {'image/jpeg', 'image/png'}
if file.content_type not in ALLOWED:
    raise ValueError("Invalid file type")
if file.content_length > 10 * 1024 * 1024:  # 10MB
    raise ValueError("File too large")
file.save(f"/uploads/{uuid4()}{ext}")
```
- **confidence**: `0.9`
- **harden_status**: `none`

---

## SEED-022: 过早优化

- **tag**: `#engineering #premature-optimization`
- **domain**: `global`
- **symptom**: 代码复杂难读，为了"可能"的性能瓶颈
- **root**: 没有 profiling 数据就做优化
- **fix**: 先写清楚可读的代码，profile 后再针对性优化
- **anti_code**: 使用复杂的位运算替代简单的数学运算，没有证据表明是瓶颈
- **pos_code**: 用最清晰的写法，等 benchmark 指出瓶颈再优化
- **confidence**: `0.8`
- **harden_status**: `none`
