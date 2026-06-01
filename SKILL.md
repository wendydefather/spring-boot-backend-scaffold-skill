---
name: spring-boot-backend-scaffold
description: 专门用于按照特定的 MVC 架构和技术栈从零开始搭建 Spring Boot 后端脚手架项目。适用于需要快速生成符合工业级开发规范（Java 8, Spring Boot 2.4.2, MyBatis-Plus, JWT, MapStruct）的后端服务场景。
---

# Spring Boot 后端脚手架生成器

## 核心架构原则

1.  **MVC 分层与 JavaBean 角色**：
    *   `Query`: 负责搜索/分页参数。
    *   `DTO`: 负责业务流转。
    *   `PO (Entity)`: 数据库镜像，严禁业务逻辑。
    *   `VO`: 前端定制，负责脱敏和格式化。
    *   **核心原则**：Controller 绝对不能直接接触 PO。
2.  **对象转化与工具类规范**：
    *   **静态泛型工具类**（如基于 BeanUtils 的封装）：必须放在 `utils` 包下。
    *   **业务对象转换**：必须使用 **MapStruct** 处理 PO/DTO/VO 等定制化业务对象的转换，并且必须将这些 Converter 接口放在新建的 `converter` 包中。
3.  **校验机制**：
    *   **格式校验**：Hibernate Validator 直接在 DTO/Query 上，支持分组校验。
    *   **业务校验**：统一在 Service 层。
4.  **数据流转**：
    *   入参：Query/DTO -> Controller -> Service (转 PO) -> DB。
    *   出参：DB -> PO -> Service (转 DTO/VO) -> Controller -> 前端。

## 常用工作流

### 1. 初始化项目脚手架
当用户要求“搭建项目”、“创建脚手架”或“初始化后端”时：
1.  **首要步骤**：必须先询问用户预期的“基础包名”（Base Package Name），例如 `com.company.app`。
2.  生成完整的目录树结构，并使用用户提供的包名。
3.  提供 `pom.xml`（包含 Spring Boot 2.4.2, MyBatis-Plus, MapStruct, Redis, Kafka, Swagger, JWT 等）。
4.  提供核心配置文件（`application.yml`, `logback-spring.xml` 等）以及基础工程文件（如 `Dockerfile`, `.dockerignore`, `.gitignore`，请参考 `assets/templates/` 目录）。
5.  提供基础工具类（`Result`, `UserContextHolder`, `TraceIdInterceptor`, `GlobalExceptionHandler`）。
6.  **默认生成示例代码**：初始化完成后，必须参考 [examples/student_crud.md](examples/student_crud.md) 在项目中自动生成一套完整的 `Student` 增删改查业务代码（包含 PO、DTO、VO、Controller、Service、Mapper、MapStruct Converter 以及对应的 `sql/schema.sql` 建表脚本等），作为最佳实践供用户参考。

### 2. 开发业务模块
当用户要求“开发模块”、“增加接口”或“实现用户模块”时：
1.  从数据库 Schema 开始，提供 SQL。
2.  按照四层 JavaBean 角色生成对应的类。
3.  使用 MapStruct 生成 Mapper 接口。
4.  实现 Service 逻辑，包含业务校验。
5.  实现 Controller，包含格式校验和统一返回。
6.  编写对应的单元测试（如对 Service 层逻辑使用 JUnit 5 + Mockito 进行隔离测试）。
7.  **示例参考**：具体的代码生成标准、JavaBean 转化规范及单元测试写法，请严格参考 [examples/student_crud.md](examples/student_crud.md)。

## 参考资料
- **技术栈配置**: [references/tech_stack.md](references/tech_stack.md)
- **项目结构**: [references/project_structure.md](references/project_structure.md)
- **业务代码示例**: [examples/student_crud.md](examples/student_crud.md)

## 规范文件
常用的 Dockerfile 和配置文件模板请参考 [assets/templates/](assets/templates/)。
