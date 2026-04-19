# DiffUtils 实战：Java 代码对比

> 来源：微信公众号 - 开元俱乐部

## 核心概念

java-diff-utils (v4.16) 是 Java 文本差异对比库。

### 核心类

1. **DiffUtils** - 工具入口，计算差异
2. **Patch** - 差异集合
3. **Delta** - 最小变更单元 (INSERT/DELETE/CHANGE)
4. **DiffRowGenerator** - 可视化对比

### 基础用法

```java
Patch<String> patch = DiffUtils.diff(original, revised);
for (AbstractDelta<String> delta : patch.getDeltas()) {
    System.out.println("类型: " + delta.getType());
}
```

### Unified Diff 格式

```java
List<String> unifiedDiff = UnifiedDiffUtils.generateUnifiedDiff(
    "file_v1.txt", "file_v2.txt", original, patch, 0
);
```

### 行内高亮对比

```java
DiffRowGenerator generator = DiffRowGenerator.create()
    .showInlineDiffs(true)
    .inlineDiffByWord(true)
    .oldTag(f -> f ? "<span class='del'>" : "</span>")
    .newTag(f -> f ? "<span class='ins'>" : "</span>")
    .build();
```

## 企业级 JSON 审计

```java
Gson gson = new GsonBuilder().setPrettyPrinting().create();
String oldJson = gson.toJson(oldObj);
List<String> oldLines = Arrays.asList(oldJson.split("\n"));
Patch<String> patch = DiffUtils.diff(oldLines, newLines);
```

## 注意事项

1. 限制文本大小（<5MB）防止 OOM
2. 统一换行符：text.replaceAll("\r\n", "\n")
3. 指定编码：StandardCharsets.UTF_8