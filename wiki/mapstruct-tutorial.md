---
title: MapStruct详细使用教程
type: concept
tags: [Java, MapStruct, 对象映射]
date: 2026-04-14
---

# MapStruct详细使用教程

## 一、简介

MapStruct 是基于 JSR 269 的 Java 注解处理器，在编译时自动生成类型安全、无反射的对象映射代码。与运行时反射的 BeanUtils 相比，性能接近手写 getter/setter。

核心优势：
- **高性能**：编译时生成代码，无运行时反射开销
- **类型安全**：编译期校验字段匹配，早期发现错误
- **零依赖**：仅需注解处理器，无额外运行时依赖

## 二、Maven 依赖配置

```xml
<properties>
    <org.mapstruct.version>1.5.5.Final</org.mapstruct.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.mapstruct</groupId>
        <artifactId>mapstruct</artifactId>
        <version>${org.mapstruct.version}</version>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <configuration>
                <annotationProcessorPaths>
                    <path>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok</artifactId>
                        <version>1.18.38</version>
                    </path>
                    <path>
                        <groupId>org.mapstruct</groupId>
                        <artifactId>mapstruct-processor</artifactId>
                        <version>${org.mapstruct.version}</version>
                    </path>
                </annotationProcessorPaths>
            </configuration>
        </plugin>
    </plugins>
</build>
```

**注意**：Lombok 必须在 MapStruct 之前，否则生成的映射代码会缺少 setter。

## 三、快速入门

### 1. 定义源和目标类

```java
// 源对象 Entity
public class User {
    private Long id;
    private String username;
    private String email;
    private LocalDateTime createTime;
}

// 目标对象 DTO
public class UserDTO {
    private Long id;
    private String name;
    private String mail;
    private String createdAt;
}
```

### 2. 定义 Mapper 接口

```java
@Mapper
public interface UserMapper {
    UserMapper INSTANCE = Mappers.getMapper(UserMapper.class);

    @Mapping(source = "username", target = "name")
    @Mapping(source = "email", target = "mail")
    @Mapping(source = "createTime", target = "createdAt", dateFormat = "yyyy-MM-dd HH:mm:ss")
    UserDTO toDTO(User user);
}
```

### 3. 使用

```java
User user = new User();
user.setId(1L);
user.setUsername("Tom");
user.setEmail("tom@example.com");

UserDTO dto = UserMapper.INSTANCE.toDTO(user);
```

编译后 MapStruct 自动生成 `UserMapperImpl` 实现类。

## 四、进阶用法

### 1. 字段名不一致

```java
@Mapping(source = "username", target = "name")
UserDTO toDTO(User user);
```

### 2. 多个源对象映射到一个目标

```java
@Mapping(source = "user.username", target = "name")
@Mapping(source = "address.city", target = "city")
UserDTO toDTO(User user, Address address);
```

### 3. 忽略字段

```java
@Mapping(target = "password", ignore = true)
UserDTO toDTO(User user);
```

### 4. 集合映射

```java
List<UserDTO> toDTOList(List<User> users);
```

### 5. 嵌套对象映射

```java
@Mapping(source = "address.street", target = "streetName")
UserDTO toDTO(User user);
```

### 6. 自定义转换方法

```java
@Mapper(uses = DateUtil.class)
public interface UserMapper {
    @Mapping(source = "birthday", target = "age", qualifiedByName = "calculateAge")
    UserDTO toDTO(User user);
}
```

### 7. 表达式

```java
@Mapping(target = "adult", expression = "java(user.getAge() >= 18)")
UserDTO toDTO(User user);
```

### 8. 常量

```java
@Mapping(target = "type", constant = "VIP")
UserDTO toDTO(User user);
```

## 五、与 Spring 集成

### 1. 配置 componentModel

```java
@Mapper(componentModel = "spring")
public interface UserMapper {
    UserDTO toDTO(User user);
}
```

### 2. 依赖注入

```java
@Service
public class UserService {
    @Autowired
    private UserMapper userMapper;

    public UserDTO getUser(Long id) {
        return userMapper.toDTO(userRepository.findById(id));
    }
}
```

### 3. 增量更新

```java
@Mapper
public interface UserUpdateMapper {
    @BeanMapping(nullValuePropertyMappingStrategy = NullValuePropertyMappingStrategy.IGNORE)
    void updateFromDTO(UserDTO dto, @MappingTarget User user);
}
```

## 六、双向映射

```java
@Mapper
public interface UserMapper {
    @InheritConfiguration
    UserDTO toDTO(User user);

    @InheritInverseConfiguration
    User toEntity(UserDTO dto);
}
```

## 七、常用注解

| 注解 | 说明 |
|------|------|
| @Mapper | 标记为映射器 |
| @Mapping | 指定字段映射 |
| @Mappings | 多个映射 |
| @MappingTarget | 更新目标对象 |
| @BeanMapping | 映射策略配置 |
| @Named | 命名转换方法 |
| @Ignore | 忽略字段 |

## 八、常见问题

1. **不生成实现类**：检查 annotation processing 是否开启
2. **Lombok 冲突**：添加 lombok-mapstruct-binding 依赖
3. **字段不匹配**：使用 @Mapping 显式指定