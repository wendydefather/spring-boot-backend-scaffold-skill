# 技术栈与开发规范详情

## 1. 基础信息
- **Java 版本**: JDK 8
- **Spring Boot**: 2.4.2
- **构建工具**: Maven

## 2. 数据库与 ORM
- **数据库**: PostgreSQL
- **ORM**: MyBatis-Plus
- **功能配置**:
    - 逻辑删除
    - 乐观锁插件
    - 自动填充拦截器 (create_time, update_time)
    - 分页插件

## 3. 核心中间件
- **Redis**: 序列化方案配置，提供 `RedisTemplate`。
- **Kafka**: 生产者/消费者基础结构。
- **Swagger**: Springfox 3.0.0 兼容配置。

## 4. 安全认证
- **机制**: JWT (JSON Web Token)
- **存储**: ID 存入基于 `ThreadLocal` 的 `UserContextHolder`。
- **加密**: 密码使用 BCrypt 加盐加密。

## 5. 全局规范
- **响应结构**: `Result<T>` (code, msg, data, timestamp)。
- **异常处理**: `@RestControllerAdvice` 拦截 `Validation` 异常和 `BusinessException`。
- **跨域**: CORS 全局配置。
- **日志**: 
    - SLF4J + Logback。
    - MDC 传递全局唯一 `traceId`。
    - AOP 记录 Web 请求详情（URL, IP, 入参, 出参, 耗时）。

## 6. 测试
- **框架**: JUnit + Spring Boot Test + Mockito。
- **要求**: 展示 Service 层和 Mapper 层的单元测试 Demo。
