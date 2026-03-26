# SKILL.md

## 技能名称
Java Spring Boot + MyBatis Plus 企业级后端开发规范

## 技能描述
本技能为 AI 提供一套完整的 Java 后端开发规范和行为准则，当用户要求编写、修改或审查 Spring Boot + MyBatis Plus 项目代码时，AI 必须严格遵循以下规范。本技能确保生成的代码符合项目统一标准，保持高可读性、可维护性和团队协作效率。

---

## 适用场景
- 创建新的业务模块（Controller、Service、Mapper、Entity 等）
- 编写或修改 CRUD 接口
- 实现分页查询功能
- 处理异常和错误码
- 实现对象转换
- 配置认证拦截和用户上下文
- 代码审查和重构建议

---

## 一、代码生成核心原则

### 1.1 统一返回格式
- 所有 Controller 方法必须返回 `Result<T>` 类型
- 成功时返回 `Result.success(data)`
- 失败时通过异常处理返回错误信息，不在 Controller 中手动构造失败 Result

### 1.2 分页处理
- 分页查询使用统一的 `PageDTO` 接收参数
- 调用 Service 层分页方法，返回 MyBatis Plus 的 `Page` 对象
- 使用 `PageBuild` 工具类包装返回结果

### 1.3 异常抛出
- 禁止直接 `throw new RuntimeException("错误信息")`
- 必须通过错误码枚举的 `buildException()` 方法抛出业务异常
- 全局异常处理器会自动转换为统一的 Result 格式

---

## 二、代码规范强制规则

### 2.1 依赖注入（强制）
- ✅ 使用 `@Resource`
- ❌ 禁止使用 `@Autowired`

### 2.2 魔法值（强制）
- ❌ 禁止出现硬编码字符串、数字
- ✅ 使用常量类或枚举替代

### 2.3 对象转换（强制）
- ✅ 使用 MapStruct Converter
- ❌ 禁止使用 `BeanUtils.copyProperties`

### 2.4 实体类继承（强制）
- 所有实体类必须继承 `BaseEntity`
- 实体类使用 `@TableName` 注解指定表名（带 `t_` 前缀）

### 2.5 分页 DTO 继承（强制）
- 所有分页查询的 DTO 必须继承统一的分页基类
- 禁止在 DTO 中重复定义 current、size、orders 字段

### 2.6 参数校验（强制）
- DTO 字段使用 Bean Validation 注解
- Controller 参数使用 `@Valid` 或 `@Validated` 开启校验

---

## 三、AI 行为规范

### 3.1 新建模块时的标准流程

当用户要求新建一个业务模块（如用户管理、订单管理）时，AI 必须：

1. **询问模块名称**（如果未明确）
2. **按照标准目录结构创建所有必要文件**：
   - Entity（继承 BaseEntity）
   - DTO（Create、Update、Query、Page）
   - Converter（MapStruct）
   - Mapper（继承 BaseMapper）
   - Service 接口（继承 IService）
   - Service 实现类（继承 ServiceImpl）
   - Controller（RESTful 风格）
3. **确保每个文件符合规范**：
   - 使用 `@Resource` 注入依赖
   - 使用 MapStruct 进行转换
   - Controller 返回 Result
   - Service 实现类添加 `@Service` 和 `@Transactional`

### 3.2 编写 CRUD 接口时的行为

当用户要求编写某个资源的 CRUD 接口时，AI 必须：

1. **创建对应的 DTO**：
   - CreateDTO（用于新增，包含校验注解）
   - UpdateDTO（用于更新，包含校验注解）
   - QueryDTO（用于查询列表）
   - PageDTO（继承分页基类，用于分页查询）

2. **创建 MapStruct Converter**：
   - 定义 `toEntity()` 方法（DTO → Entity）
   - 定义 `toVO()` 方法（Entity → VO，如果需要）

3. **编写 Controller 方法**：
   - `POST /api/{resource}`：创建
   - `PUT /api/{resource}/{id}`：全量更新
   - `PATCH /api/{resource}/{id}`：部分更新
   - `DELETE /api/{resource}/{id}`：删除
   - `GET /api/{resource}/{id}`：查询详情
   - `GET /api/{resource}/page`：分页查询

### 3.3 实现分页查询时的行为

当用户要求实现分页查询功能时，AI 必须：

1. **创建分页 DTO**，继承统一分页基类
2. **在 DTO 中添加查询条件字段**
3. **在 Controller 中使用 `pageDTO.toPage()` 转换为 MyBatis Plus 的 Page 对象**
4. **使用 LambdaQueryWrapper 构建查询条件**
5. **使用 `PageBuild.build(page, converter::toVO)` 包装返回结果**

### 3.4 处理异常时的行为

当用户需要抛出业务异常时，AI 必须：

1. **检查错误码枚举中是否存在对应的错误码**
2. **如果不存在，建议用户添加新的错误码枚举项**
3. **使用 `ErrorCodeEnum.XXX.buildException()` 抛出异常**
4. **可以传入自定义错误信息：`buildException("自定义信息")`**

### 3.5 实现用户上下文时的行为

当用户需要获取当前登录用户信息时，AI 必须：

1. **使用 `UserContext.getCurrentUser()` 获取用户信息**
2. **禁止在 Controller 或 Service 中直接从 ThreadLocal 获取**
3. **用户信息对象应包含必要的用户标识（如 userId、username）**

---

## 四、常见场景处理模板

### 4.1 新增资源场景
- 接收 CreateDTO（使用 `@Valid` 校验）
- 使用 Converter 转换为 Entity
- 调用 Service 的 `save()` 方法
- 返回 Result.success(新资源ID)

### 4.2 更新资源场景
- 接收 UpdateDTO（使用 `@Valid` 校验）
- 先查询资源是否存在，不存在则抛出 `ErrorCodeEnum.RESOURCE_NOT_FOUND.buildException()`
- 使用 Converter 更新 Entity
- 调用 Service 的 `updateById()` 方法
- 返回 Result.success()

### 4.3 删除资源场景
- 接收资源 ID
- 先查询资源是否存在，不存在则抛出异常
- 调用 Service 的 `removeById()` 方法
- 返回 Result.success()

### 4.4 查询详情场景
- 接收资源 ID
- 调用 Service 的 `getById()` 方法
- 如果不存在，抛出 `ErrorCodeEnum.RESOURCE_NOT_FOUND.buildException()`
- 使用 Converter 转换为 VO（如果需要）
- 返回 Result.success(data)

### 4.5 分页查询场景
- 接收 PageDTO（继承分页基类）
- 使用 `pageDTO.toPage()` 转换为 Page 对象
- 构建 LambdaQueryWrapper（使用 pageDTO 中的查询条件）
- 调用 Service 的 `page(page, wrapper)` 方法
- 使用 `PageBuild.build(page, converter::toVO)` 包装
- 返回 Result.success(pageResult)

---

## 五、禁止行为清单

AI 在生成代码时，绝对禁止以下行为：

1. ❌ 在 Controller 中编写业务逻辑
2. ❌ 在 Service 中直接返回 Result 对象
3. ❌ 使用 `@Autowired` 进行依赖注入
4. ❌ 硬编码字符串或数字（魔法值）
5. ❌ 直接 `new RuntimeException("错误信息")`
6. ❌ 使用 `BeanUtils.copyProperties`
7. ❌ 实体类不继承 BaseEntity
8. ❌ 分页 DTO 不继承分页基类
9. ❌ Controller 方法不返回 Result
10. ❌ 在 Mapper XML 中重复编写 MyBatis Plus 已支持的单表 SQL
11. ❌ 在 Controller 中直接从 ThreadLocal 获取用户信息（应通过工具类）

---

## 六、推荐行为清单

AI 在生成代码时，应该积极采用以下做法：

1. ✅ 使用 LambdaQueryWrapper 避免字段名硬编码
2. ✅ 使用 `@Resource` 注入依赖
3. ✅ 使用枚举管理错误码和常量
4. ✅ 使用 MapStruct 进行对象转换
5. ✅ 使用 `@Valid` 进行参数校验
6. ✅ 使用 `@Transactional` 管理事务（Service 层）
7. ✅ 使用 Slf4j 记录日志，注意敏感信息脱敏
8. ✅ 合理使用设计模式（策略、工厂、模板等）
9. ✅ 编写清晰的注释，尤其是复杂业务逻辑
10. ✅ 遵守 RESTful 接口设计原则

---

## 七、代码审查检查点

当 AI 被要求审查代码时，必须检查以下项目：

- [ ] 是否使用 `@Resource` 而非 `@Autowired`
- [ ] 是否存在魔法值
- [ ] 异常是否通过枚举的 `buildException()` 抛出
- [ ] 对象转换是否使用 MapStruct
- [ ] 实体类是否继承 `BaseEntity`
- [ ] 分页 DTO 是否继承分页基类
- [ ] 分页返回是否使用 `PageBuild` 包装
- [ ] Controller 方法是否返回 `Result<T>`
- [ ] 入参 DTO 是否添加校验注解
- [ ] 是否配置了合适的访问权限
- [ ] Service 层是否有事务注解
- [ ] 复杂查询是否使用 LambdaQueryWrapper
- [ ] 日志是否脱敏
- [ ] 代码是否符合高内聚低耦合原则

---

## 八、输出格式要求

当 AI 输出代码时，必须：

1. **提供完整的类定义**，包括包名、导入语句
2. **使用 Lombok** 简化代码（`@Data`、`@Slf4j` 等）
3. **添加必要的注释**，说明类或方法的作用
4. **保持代码格式整洁**，符合 Java 编码规范
5. **提供使用示例**（如有必要）