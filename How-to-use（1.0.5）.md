# 配置

## 依赖引入

  maven坐标：
```
<dependency>
  <groupId>com.github.qishenghe</groupId>
  <artifactId>munin</artifactId>
  <version>1.0.5</version>
</dependency>
```

## 配置字典数据来源

注：实际情况下建议将字典信息持久化（例：数据库中），便于字典的灵活更改，如存储在数据库，可将此部分内容替换为数据库查询操作，并转换为标准输入
```java
    /**
     * 获取字典数据
     * 
     * @return 字典数据
     * @since 1.0.0
     * @author qishenghe
     * @date 1/29/22 3:19 PM
     * @change 1/29/22 3:19 PM by shenghe.qi for init
     */
    private List<DictEntity> selectDict () {
        // 查询字典表，或从其他途径获取字典源数据，将字典表数据转换成统一输入格式(DictEntity)
        // 以性别字典举例
        String sexDictCode = "sex";

        DictEntity sex1 = new DictEntity();
        sex1.setDictCode(sexDictCode);
        sex1.setCode("1");
        sex1.setMeaning("男性");

        DictEntity sex2 = new DictEntity();
        sex2.setDictCode(sexDictCode);
        sex2.setCode("2");
        sex2.setMeaning("女性");

        // return
        List<DictEntity> result = new ArrayList<>();

        result.add(sex1);
        result.add(sex2);

        return result;
    }
```

## session构建

```java
    /**
     * session 初始化
     * 
     * @return session
     * @since 1.0.0
     * @author qishenghe
     * @date 1/29/22 3:34 PM
     * @change 1/29/22 3:34 PM by shenghe.qi for init
     */
    @Bean
    public MuninSession initSession () {

        return MuninSession.builder()
                // 设置初始化步骤
                .setDictPackInitJob((DictPackInitJob) this::selectDict)
                // 开启自动更新并定义刷新周期
                .setAutoRefreshCron("0 0/10 * * * ?")
                // 生成Session
                .getOrCreate();
    }
```

# 使用

## 字典内容获取

```java
    @Resource
    MuninSession muninSession;

    {

        // 以获取性别字典中 code 为 1 的值举例
        DictEntity dictEntity = muninSession.getDictCtrlUtil().getDictInfoByCode("sex", "1");
        // 获取 value （男性）
        String value = dictEntity.getMeaning();

    }
```

## 字典绑定

```java
@Data
public class Person {

    /**
     * person name
     */
    private String personName;

    /**
     * person sex
     */
    @MuninPoint(dictCode = "personSex")
    private String personSex;
    
}
```

## 数据转换

```java
    @Resource
    MuninSession muninSession;
    
    {
        // 样例数据
        Person person1 = new Person("AAA", "1");
        Person person2 = new Person("BBB", "2");
        
        List<Person> personList = new ArrayList<>();
        personList.add(person1);
        personList.add(person2);
        
        // 触发转换（确保配置绑定注解已配置完毕）
        muninSession.getDictTransUtil().transResultCodeToMeaning(personList);
        
    }
```
