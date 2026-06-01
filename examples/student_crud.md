# Student CRUD 示例代码

本示例基于一个 `Student` 实体（name, sex, age），展示规范中的四层 JavaBean 角色转化（PO <-> DTO <-> VO）以及 Controller、Service、Mapper 的具体实现。

## 1. 数据库脚本与 PO (Entity)

数据库中仅包含基础字段和通用字段。建表脚本建议默认生成在项目根目录下的 `sql/schema.sql` 文件中。

```sql
CREATE TABLE student (
    id BIGINT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    sex VARCHAR(10),
    age INT,
    create_time TIMESTAMP,
    update_time TIMESTAMP,
    deleted INT DEFAULT 0
);
```

```java
@Data
@TableName("student")
public class Student {
    @TableId(type = IdType.ASSIGN_ID)
    private Long id;
    private String name;
    private String sex;
    private Integer age;
    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createTime;
    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updateTime;
    @TableLogic
    private Integer deleted;
}
```

## 2. JavaBean 角色 (Query, DTO, VO)

### StudentQuery (用于分页、搜索条件入参)
```java
@Data
public class StudentQuery {
    private String name;
    private Integer minAge;
    private Integer maxAge;
    
    // 分页参数：实际项目中建议继承公共的 PageQuery
    private Integer pageNo = 1;
    private Integer pageSize = 10;
}
```

### StudentDTO (用于增改入参及业务流转)
```java
@Data
public class StudentDTO {
    private Long id;
    
    @NotBlank(message = "姓名不能为空")
    private String name;
    
    private String sex;
    
    @Min(value = 0, message = "年龄不能小于0")
    private Integer age;
}
```

### StudentVO (用于返回前端展示)
```java
@Data
public class StudentVO {
    private String id; // 雪花算法ID给前端时常转为String防精度丢失
    private String name;
    private String sex;
    private Integer age;
    private LocalDateTime createTime;
}
```

## 3. MapStruct 转换接口

必须使用 MapStruct 处理对象转换。注意：Converter 接口必须存放在 `converter` 包中。
```java
// 包路径示例：com.company.app.converter.StudentConverter
@Mapper(componentModel = "spring")
public interface StudentConverter {
    
    // DTO -> PO
    Student dtoToPo(StudentDTO dto);
    
    // PO -> VO
    StudentVO poToVo(Student po);
    
    List<StudentVO> poListToVoList(List<Student> poList);
}
```

## 4. Mapper 接口 (MyBatis-Plus)
```java
@Mapper
public interface StudentMapper extends BaseMapper<Student> {
}
```

## 5. Service 层
业务校验在这一层进行，与 DB 交互必须是 PO。

```java
public interface StudentService extends IService<Student> {
    Long createStudent(StudentDTO dto);
    void updateStudent(StudentDTO dto);
    StudentVO getStudentById(Long id);
    
    // 普通列表查询
    List<StudentVO> listStudents(StudentQuery query);
    
    // 分页查询
    Page<StudentVO> pageStudents(StudentQuery query);
}

@Service
@RequiredArgsConstructor
public class StudentServiceImpl extends ServiceImpl<StudentMapper, Student> implements StudentService {
    
    private final StudentConverter converter;

    @Override
    public Long createStudent(StudentDTO dto) {
        // 业务校验，如名字重复
        LambdaQueryWrapper<Student> query = new LambdaQueryWrapper<>();
        query.eq(Student::getName, dto.getName());
        if (this.count(query) > 0) {
            throw new BusinessException("学生姓名已存在");
        }
        
        // 转化 PO 并保存
        Student student = converter.dtoToPo(dto);
        this.save(student);
        return student.getId();
    }

    @Override
    public void updateStudent(StudentDTO dto) {
        if (dto.getId() == null) {
            throw new BusinessException("ID 不能为空");
        }
        Student student = converter.dtoToPo(dto);
        this.updateById(student);
    }

    @Override
    public StudentVO getStudentById(Long id) {
        Student student = this.getById(id);
        if (student == null) {
            throw new BusinessException("学生不存在");
        }
        return converter.poToVo(student);
    }

    @Override
    public List<StudentVO> listStudents(StudentQuery query) {
        LambdaQueryWrapper<Student> wrapper = buildQueryWrapper(query);
        List<Student> list = this.list(wrapper);
        return converter.poListToVoList(list);
    }

    @Override
    public Page<StudentVO> pageStudents(StudentQuery query) {
        LambdaQueryWrapper<Student> wrapper = buildQueryWrapper(query);
        Page<Student> page = new Page<>(query.getPageNo(), query.getPageSize());
        Page<Student> poPage = this.page(page, wrapper);
        
        // 转换 Page 结果
        Page<StudentVO> voPage = new Page<>(poPage.getCurrent(), poPage.getSize(), poPage.getTotal());
        voPage.setRecords(converter.poListToVoList(poPage.getRecords()));
        return voPage;
    }

    private LambdaQueryWrapper<Student> buildQueryWrapper(StudentQuery query) {
        LambdaQueryWrapper<Student> wrapper = new LambdaQueryWrapper<>();
        if (query != null) {
            wrapper.like(query.getName() != null && !query.getName().isEmpty(), Student::getName, query.getName());
            wrapper.ge(query.getMinAge() != null, Student::getAge, query.getMinAge());
            wrapper.le(query.getMaxAge() != null, Student::getAge, query.getMaxAge());
        }
        wrapper.orderByDesc(Student::getCreateTime);
        return wrapper;
    }
}
```

## 6. Controller 层
Controller 层直接接收 Query 或 DTO，返回 VO，绝对不接触 PO。所有参数校验使用 `@Valid` / `@Validated`。

```java
@RestController
@RequestMapping("/students")
@RequiredArgsConstructor
public class StudentController {

    private final StudentService studentService;

    @PostMapping
    public Result<Long> createStudent(@Valid @RequestBody StudentDTO dto) {
        Long id = studentService.createStudent(dto);
        return Result.success(id);
    }

    @PutMapping
    public Result<Void> updateStudent(@Valid @RequestBody StudentDTO dto) {
        studentService.updateStudent(dto);
        return Result.success();
    }

    @GetMapping("/{id}")
    public Result<StudentVO> getStudent(@PathVariable Long id) {
        StudentVO vo = studentService.getStudentById(id);
        return Result.success(vo);
    }

    @GetMapping("/list")
    public Result<List<StudentVO>> listStudents(StudentQuery query) {
        List<StudentVO> list = studentService.listStudents(query);
        return Result.success(list);
    }

    @GetMapping("/page")
    public Result<Page<StudentVO>> pageStudents(StudentQuery query) {
        Page<StudentVO> page = studentService.pageStudents(query);
        return Result.success(page);
    }
}
```

## 7. Kafka 消息消费层 (MQ Listener)
通过 Kafka 消息队列异步添加学生信息。消息体应为 `StudentDTO` 的 JSON 序列化字符串。

```java
@Component
@Slf4j
@RequiredArgsConstructor
public class StudentKafkaConsumer {

    private final StudentService studentService;
    private final ObjectMapper objectMapper; // Spring Boot 默认注入的 JSON 处理工具

    @KafkaListener(topics = "student-create-topic", groupId = "oee-student-group")
    public void consumeCreateStudentMessage(ConsumerRecord<String, String> record) {
        log.info("接收到创建学生消息: {}", record.value());
        try {
            // 将消息反序列化为 DTO
            StudentDTO dto = objectMapper.readValue(record.value(), StudentDTO.class);
            
            // 调用 Service 层复用业务逻辑
            studentService.createStudent(dto);
            
            log.info("异步创建学生成功，姓名: {}", dto.getName());
        } catch (Exception e) {
            log.error("消费创建学生消息失败，消息内容: {}", record.value(), e);
            // 在实际业务中，可以考虑抛出异常触发重试或放入死信队列 (DLQ)
        }
    }
}
```

## 8. 单元测试 (Unit Tests)

采用 JUnit 5 和 Mockito 对 Service 层进行单元测试。测试 Service 层逻辑时，应 Mock 掉与之交互的 Mapper 和 Converter，实现隔离测试。

```java
@ExtendWith(MockitoExtension.class)
public class StudentServiceTest {

    @InjectMocks
    private StudentServiceImpl studentService;

    @Mock
    private StudentMapper studentMapper; // MyBatis-Plus ServiceImpl 中的 baseMapper 会被 Mockito 注入

    @Mock
    private StudentConverter studentConverter;

    @Test
    public void testGetStudentById_Success() {
        // Arrange
        Long id = 1L;
        Student student = new Student();
        student.setId(id);
        student.setName("张三");

        StudentVO vo = new StudentVO();
        vo.setId(String.valueOf(id));
        vo.setName("张三");

        when(studentMapper.selectById(id)).thenReturn(student);
        when(studentConverter.poToVo(student)).thenReturn(vo);

        // Act
        StudentVO result = studentService.getStudentById(id);

        // Assert
        assertNotNull(result);
        assertEquals("张三", result.getName());
        verify(studentMapper, times(1)).selectById(id);
    }

    @Test
    public void testGetStudentById_NotFound() {
        // Arrange
        Long id = 2L;
        when(studentMapper.selectById(id)).thenReturn(null);

        // Act & Assert
        BusinessException exception = assertThrows(BusinessException.class, () -> {
            studentService.getStudentById(id);
        });
        assertEquals("学生不存在", exception.getMessage());
    }
}
```
