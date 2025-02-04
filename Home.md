# Mybatis-3.5.19官方源码中文注释

官网地址：https://mybatis.org/mybatis-3/


## 插件机制
责任链模式：
- InterceptorChain（洋葱模型，一层包一层）
```
for(Interceptor interceptor : list) { 
    proxy = interceptor.plugin(proxy) = new Proxy(inteceptor); 
}
```
- Interceptor
- Plugin：接口（MethodHandler）、字段（interceptor）、工厂方法（`plugin#wrap(target, interceptor, signatureMap)`）

调用场景：  
Configuration对象中创建四个接口对象，interceptorChain.pluginAll(target)。

## Configuration（核心）
- MappedStatement：getMappedStatement()
- org.apache.ibatis.mapping.Environment：getEnvironment()
- ParameterHandler： newParameterHandler()
- StatementHandler： newStatementHandler()
- Executor
- ResultSetHandler： newResultSetHandler()


## Executor
Executor子类：
- SimpleExecutor（默认）
- CacheExecutor（缓存）
- BatchExecutor（批量）
- ReuseExecutor

Executor的核心方法：
- newExecutor()
- update(MappedStatement ms)：增删改都是通过这个接口实现
- query(MappedStatement ms)
- queryCursor(MappedStatement ms)
- commit(boolean)
- rollback(boolean)

## mapping
#### MappedStatement
字段：
- statementType
- resultSetType
- parameterMap
- resultMaps
- useCache
- keyGenerator

### ParameterMapping
入参字段映射

ParameterMap：parameterMappings

### ResultMapping
回参字段映射

ResultMap：resultMappings

### Environment
transactionFactory
dataSource

## session
### SqlSessionFactoryBuilder 
工厂方法：SqlSessionFactory build();

### SqlSessionFactory
默认工厂类：DefaultSqlSessionFactory  
字段：configuration  
工厂方法： openSession()

### SqlSession
默认Session：DefaultSession
```
openSessionFromDataSource() {
    transactionFactory.newTransaction();
}
```

字段：
- configuration
- executor
- autoCommit
- cursorList ：查询结果的游标列表

重要方法：
- CURD:
  - selectOne/selectList/selectMap/selectCursor
  - update
  - insert
  - delete
- getMapper(T clazz)：BlogMapper
- getConnection()

## datasource
datasource是jdbc的javax.sql.DataSource接口。
Mybatis内置三大数据源：jndi、pooled、unpooled，但实际开发中，一般不使用内置数据源。  
和Spring配合使用时，Spring会根据相关sql配置提供DataSource。

## transaction
### transaction
对java.sql.Connection包装

### jdbc
JdbcTransaction
字段：
- java.sql.Connection connection
- javax.sql.DataSource dataSource
JdbcTransactionFactory

### spring
- mybatis-spring包
- SpringManagedTransaction
- SpringManagedTransactionFactory

### TypeHandler
MyBatis 不会通过检测数据库元信息来决定使用哪种类型，因为Mybatis直到执行时才知道数据库的字段数据类型。

字段：
- javaType
- jdbcType

### 基类
BaseTypeHandler<T>的T ，可被配置文件<typeHandler>或者@MappedTypes 定义的javaType类型覆盖

### 泛型类型处理器
EnumTypeHandler/JsonTypeHandler

### ObjectFactory
每次 MyBatis 创建结果对象的新实例时，它都会使用一个对象工厂（ObjectFactory）实例来完成实例化工作。

默认的对象工厂需要做的仅仅是实例化目标类，要么通过默认无参构造方法，要么通过存在的参数映射来调用带有参数的构造方法。 如果想覆盖对象工厂的默认行为，可以通过创建自己的对象工厂来实现。

## extension
### Language Driver
在mybatis可以使用各种脚本语言来定义在mapper.xml文件中的动态sql
- XML（默认）
- velocity
- freemarker

### VFS
Virtual File System，虚拟文件系统，为mybatis提供在应用服务中 提供文件访问的能力，目前在mybatis中基本没有使用。

ResolverUtil.find(superType, String packageName)  
在MapperRegistry、TypeHandlerRegistry、TypeAliasRegistry中 有调用，但调用方法基本没有使用。

实现类：
- DefaultVFS
- JBoss6VFS
- mybatis-plus SpringBootVFS