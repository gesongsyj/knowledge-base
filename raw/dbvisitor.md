# dbVisitor：MyBatis 史诗级替代方案

> 来源：微信公众号 - ta8210
> 日期：2024年

## 核心问题

MyBatis XML 标签（<if>、<where>、<choose>、<foreach>）冗长难维护。

## dbVisitor 解决思路

让 SQL 回归 SQL，使用规则机制。

## 核心语法

### 智能判空
```sql
SELECT * FROM tb_user
WHERE @{and, name = :name}
```
参数为 null 时自动忽略，不生成 SQL。

### 智能补全 WHERE/AND
```sql
-- 唯一条件自动补全 WHERE
SELECT * FROM tb_user
WHERE @{and, name = :name}
```

### 条件开关
```sql
-- showAll 为 false 时才追加
WHERE @{ifand, showAll = false, and is_delete = 0}
```

### IN 查询
```sql
-- 一行搞定
WHERE @{ifand, !idList.isEmpty, and id @{in, :idList}}
```

### SET 处理
```sql
UPDATE tb_user
SET @{set, name = :name, @{and, email = :email}}
```

### 分支判断 CASE
```sql
SELECT * FROM tb_user
WHERE @{case, role = :role, 'MGR' = dept_id = :deptId, 'USER' = user_id = :userId}
```

## 使用方式

1. 编程式 API (JdbcTemplate)
2. 声明式 API（注解）
3. 传统 XML 文件