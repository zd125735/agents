# AGENT.md

## 项目概述

这是一个基于 Java JDK 1.8 的企业级后端 Web 应用，采用 Spring Boot + MyBatis Plus 作为核心技术栈，Maven 作为项目构建工具。项目遵循严格的代码规范和架构设计原则，确保代码的可维护性、可扩展性和团队协作效率。

---

## 技术栈说明

- **JDK 版本**: 1.8
- **核心框架**: Spring Boot、MyBatis Plus
- **构建工具**: Maven
- **工具库**: 
  - Hutool（StrUtil、CollUtil、反射工具等）
  - Google Guava（Lists、Maps、Sets 等集合工具）
- **对象映射**: MapStruct
- **环境配置**: dev（开发环境，默认）、prod（生产环境）

---

## 一、统一接口规范

### 1.1 统一返回对象 Result\<T\>
所有 Controller 接口必须返回 `Result<T>` 格式的 JSON 数据，该对象包含以下字段：
- `success`: Boolean 类型，标识接口调用成功或失败
- `code`: String 类型，业务错误码
- `message`: String 类型，提示信息
- `data`: T 类型，实际返回的业务数据

### 1.2 分页返回封装
分页查询的返回结果必须使用 `PageBuild<T>` 工具类进行统一包装，确保分页数据结构的一致性。分页参数直接使用 MyBatis Plus 的分页对象，不额外封装。

### 1.3 统一异常处理
- 全局异常处理器统一捕获所有异常
- 异常返回格式必须为 JSON 结构，包含错误码和错误信息
- 所有业务异常通过枚举类定义的错误码抛出

---

## 二、入参与校验规范

### 2.1 DTO 入参
- 所有请求参数必须使用 DTO（Data Transfer Object）对象接收
- 禁止在 Controller 方法中直接使用实体类接收参数

### 2.2 集合对象入参
- 集合类型的入参必须使用包装类声明该集合的属性字段
- 接收时使用该包装对象，避免直接使用 List、Set 等集合类型

### 2.3 参数校验
- 使用 Bean Validation 注解（如 `@NotNull`、`@NotBlank`、`@Size` 等）进行参数校验
- Controller 层使用 `@Valid` 或 `@Validated` 开启校验
- 自定义业务校验注解按需添加

---

## 三、数据库与持久层规范

### 3.1 表命名
- 数据库表名统一添加 `t_` 前缀，如 `t_user`、`t_order`
- Entity 实体类名不需要包含 `t_` 前缀，使用驼峰命名，如 `User`、`Order`

### 3.2 实体类规范
- 所有实体类必须继承 `BaseEntity`
- `BaseEntity` 包含统一字段，具体字段见第十一条规范

### 3.3 Mapper 层
- 每个实体类对应生成一个 Mapper 接口
- Mapper 接口继承 MyBatis Plus 的 `BaseMapper`
- 复杂 SQL 写在对应的 XML 文件中
- 自动生成单表分页查询的 SQL

### 3.4 Service 层
- Service 接口必须继承 MyBatis Plus 的 `IService<Entity>`
- Service 实现类继承 `ServiceImpl<Mapper, Entity>` 并实现对应的 Service 接口

### 3.5 自动填充
- 新增操作时自动填充创建人和创建时间
- 修改操作时自动填充修改人和修改时间
- 使用 MyBatis Plus 的自动填充功能实现

---

## 四、分页规范

### 4.1 分页 DTO
提供统一的分页 DTO 基类，包含以下字段：
- `current`: 当前页码
- `size`: 每页条数
- `orders`: 排序字段列表

所有分页查询的 DTO 必须继承该分页基类，确保分页参数的一致性，并与 MyBatis Plus 的分页参数无缝对接。

---

## 五、错误码与异常处理

### 5.1 错误码枚举
- 使用枚举类统一管理所有错误码及对应的错误信息
- 枚举中包含错误码和错误信息两个核心属性

### 5.2 异常抛出方法
- 枚举中直接提供返回异常对象的方法（如 `buildException()`）
- 业务代码中抛异常时，直接使用枚举的该方法，例如：`ErrorCodeEnum.XXX.buildException()`
- 避免在代码中直接 `new RuntimeException("错误信息")`

---

## 六、认证与授权

### 6.1 登录拦截器
- 配置登录拦截器，对所有请求进行拦截校验
- 支持配置白名单接口，允许匿名访问（如登录接口、健康检查接口等）
- 白名单配置应支持灵活扩展

### 6.2 Token 管理
- 非匿名接口必须在请求头中携带 Token
- 根据 Token 解析用户身份信息
- 解析后的用户信息存储到 `ThreadLocal` 变量中
- 提供全局工具类获取当前登录用户信息

### 6.3 密码加密
- 用户登录密码必须加密存储，禁止明文存储
- 使用 BCrypt 或类似强哈希算法进行加密

---

## 七、接口风格

所有接口必须遵循 **RESTful** 风格设计：
- `GET`：查询资源（列表、详情、分页）
- `POST`：创建资源
- `PUT`：全量更新资源
- `PATCH`：部分更新资源
- `DELETE`：删除资源

URL 命名使用复数名词，如 `/api/users`、`/api/orders`

---

## 八、代码规范

### 8.1 依赖注入
- **禁用** `@Autowired` 注解
- **统一使用** `@Resource` 注解进行依赖注入

### 8.2 魔法值禁止
- 代码中禁止出现魔法值（硬编码的字符串、数字等）
- 所有常量必须提取到常量类或枚举中
- 业务相关的固定值应定义为枚举

### 8.3 代码质量
- 代码需具备良好的可读性，变量命名清晰
- 遵循高内聚低耦合原则
- 合理使用设计模式（策略模式、工厂模式、模板方法模式等）

---

## 九、对象转换

- 使用 **MapStruct** 进行对象之间的转换
- 创建独立的 `mapstruct` 包，存放所有 Converter 接口
- 禁止使用 `BeanUtils.copyProperties` 进行对象拷贝

---

## 十、项目配置

### 10.1 Maven 多环境配置
- 支持多环境配置：`dev`（开发环境，默认激活）、`prod`（生产环境）
- 使用 Maven Profile 管理不同环境的配置
- 配置文件命名规范：`application-{profile}.yml`

### 10.2 跨域配置
- 配置全局跨域支持
- 允许所有来源的跨域请求（生产环境根据实际安全策略调整）

---

## 十一、基础实体类 BaseEntity

提供统一的 `BaseEntity` 基类，所有实体类必须继承，包含以下统一字段：
- `createBy`: 创建人（新增时自动填充）
- `createTime`: 创建时间（新增时自动填充）
- `updateBy`: 修改人（修改时自动填充）
- `updateTime`: 修改时间（修改时自动填充）

---

## 十二、项目目录结构
