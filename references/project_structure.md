# 项目目录结构规范

```text
├── sql               // 数据库建表脚本目录
│   └── schema.sql    // 业务模块建表脚本
├── src
│   ├── main
│   ├── java
│   │   └── com.company.app
│   │       ├── config        // 配置类 (Swagger, Redis, MyBatis-Plus, Security)
│   │       ├── controller    // 控制器层 (入参校验, 统一返回)
│   │       ├── converter     // MapStruct 等定制化业务对象转换接口
│   │       ├── dto           // 业务流转对象
│   │       ├── entity        // 数据库持久化对象 (PO)
│   │       ├── exception     // 自定义异常与全局处理器
│   │       ├── listener      // 事件与消息监听器 (如 Kafka 消费者等)
│   │       ├── mapper        // MyBatis-Plus Mapper 接口
│   │       ├── query         // 搜索/分页查询对象
│   │       ├── security      // JWT 认证, 拦截器, UserContextHolder
│   │       ├── service       // 业务接口
│   │       │   └── impl      // 业务实现类
│   │       ├── utils         // 静态泛型工具类 (JWT, Redis, MD5/BCrypt, BeanCopyUtils)
│   │       └── vo            // 前端展示对象
│   └── resources
│       ├── mapper            // MyBatis XML 映射文件
│       ├── application.yml   // 主配置
│       ├── application-dev.yml
│       ├── application-prod.yml
│       └── logback-spring.xml
└── test
    └── java
        └── com.company.app
            ├── mapper        // Mapper 单元测试
            └── service       // Service 单元测试 (Mockito)
```
