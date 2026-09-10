# 快速开始

本页以仓库内维护的 Spring Boot 示例为入口。完整说明见[快速开始指南](https://github.com/alibaba/compileflow/blob/master/docs/zh/quick-start.md)。

## 前置条件

- JDK 17、21 或 25；构建与发布以 Java 17 为基线。
- Git。
- 无需单独安装 Maven，项目提供 Maven Wrapper。

## 运行示例

```bash
git clone https://github.com/alibaba/compileflow.git
cd compileflow
./mvnw install -pl compileflow-spring-boot-starter-tbbpm -am -DskipTests
cd examples/spring-boot-basic
../../mvnw -f pom.xml spring-boot:run
```

示例会严格校验 `flows/hello.bpm`，以 `value=40` 执行流程，并输出：

```text
Sample process completed: result=42
```

运行示例测试：

```bash
../../mvnw -f pom.xml test -Dtest=SampleApplicationTest
```

## 添加 Spring Boot Starter

当前 `master` 使用 `2.0.0-SNAPSHOT`。从源码安装所需模块后，在 Spring Boot 应用中添加：

```xml
<dependency>
    <groupId>com.alibaba.compileflow</groupId>
    <artifactId>compileflow-spring-boot-starter-tbbpm</artifactId>
    <version>2.0.0-SNAPSHOT</version>
</dependency>
```

只使用 BPMN 时选择 `compileflow-spring-boot-starter-bpmn`。需要同时支持 TBBPM 和 BPMN 时，组合使用基础 Starter 与两个格式模块，并在流程定义中明确指定 `ProcessModelType`。

## 执行流程

Starter 提供应用级、线程安全的 `ProcessEngine`。显式指定流程格式、编码和类路径资源：

```java
@Service
public final class PricingService {

    private final ProcessEngine processEngine;

    public PricingService(ProcessEngine processEngine) {
        this.processEngine = processEngine;
    }

    public int addTwo(int value) {
        ProcessDefinition definition = ProcessDefinition.classpath(
                ProcessModelType.TBBPM,
                "bpm.sample.hello",
                "flows/hello.bpm");

        ProcessResult<Map<String, Object>> result = processEngine.execute(
                definition,
                Map.of("value", value));

        return (Integer) result.orElseThrow().get("result");
    }
}
```

每种配置通常只创建一个长生命周期的引擎，不要为每个请求重复创建。应用关闭时再关闭独立创建的引擎。

## 下一步

- [Spring Boot 基础示例](https://github.com/alibaba/compileflow/tree/master/examples/spring-boot-basic)
- [订单履约完整示例](https://github.com/alibaba/compileflow/tree/master/examples/spring-boot-order-fulfillment)
- [API 参考](https://github.com/alibaba/compileflow/blob/master/docs/zh/api-reference.md)
- [配置指南](https://github.com/alibaba/compileflow/blob/master/docs/zh/configuration.md)
- [流程格式与协议](https://github.com/alibaba/compileflow/wiki/%E5%8D%8F%E8%AE%AE%E8%AF%A6%E8%A7%A3)
