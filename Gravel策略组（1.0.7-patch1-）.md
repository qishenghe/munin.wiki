# Gravel策略组简介

## 目的

本功能旨在提供更便捷的数据接入策略，降低开发成本，无缝对接原有标准输入格式，目前仅支持jdbc协议（support by version : 1.0.7-patch1 +）

# 如何使用

## 前置准备（字典表）

<img width="353" alt="image" src="https://user-images.githubusercontent.com/32754994/163798132-01ef4583-d4c9-4bc5-a5b8-c7953fd11fc2.png">

（注：准备如图所示字典表，字段名可自定义，使用时配置相关映射）

## 依赖引入

```java
        <!-- druid -->
        <dependency>
            <groupId>com.alibaba</groupId>
            <artifactId>druid</artifactId>
            <version>1.2.3</version>
        </dependency>
```

（注：需要额外引入对应的数据库驱动）

## 创建并配置Gravel策略组原子

```java
        DruidDataSource dataSource = new DruidDataSource();
        dataSource.setUrl(url);
        dataSource.setUsername(username);
        dataSource.setPassword(password);

        GravelJdbc gravelJdbc = new GravelJdbc.Builder()
                // 配置数据源
                .setDataSource(dataSource)
                // 【可选】配置数据库类型，适配方言
                .setSourceDbType(DbType.mysql)
                // 方案一：配置资源表
//                .setSourceTable("sys_dict")
                // 方案二：配置临时资源表
                .setSourceSql("(select * from sys_dict limit 0, 10)")
                // 配置字典编码列名
                .setColDictCode("type_code")
                // 配置key列名
                .setColCode("code")
                // 配置value列名
                .setColMeaning("meaning")
                .build();
```

## 创建MuninSession

```java
        // session create
        MuninSession muninSession = MuninSession.builder()
                .setDictPackInitJob(gravelJdbc.createInitJob())
                .setAutoRefreshCron("0 0/1 * * * ?")
                .getOrCreate();
```

## 执行转换

```java
        // 执行转换
        muninSession.getDictTransUtil().transResultCodeToMeaning(dataList);
```

## 完整示例

demo

```java
        DruidDataSource dataSource = new DruidDataSource();
        dataSource.setUrl(url);
        dataSource.setUsername(username);
        dataSource.setPassword(password);

        GravelJdbc gravelJdbc = new GravelJdbc.Builder()
                // 配置数据源
                .setDataSource(dataSource)
                // 【可选】配置数据库类型，适配方言
                .setSourceDbType(DbType.mysql)
                // 方案一：配置资源表
//                .setSourceTable("sys_dict")
                // 方案二：配置临时资源表
                .setSourceSql("(select * from sys_dict limit 0, 10)")
                // 配置字典编码列名
                .setColDictCode("type_code")
                // 配置key列名
                .setColCode("code")
                // 配置value列名
                .setColMeaning("meaning")
                .build();

        // session create
        MuninSession muninSession = MuninSession.builder()
                .setDictPackInitJob(gravelJdbc.createInitJob())
                .setAutoRefreshCron("0 0/1 * * * ?")
                .getOrCreate();

        // 【测试数据集】
        List<Person> dataList = createDataList();

        for (Person singlePerson : dataList) {
            System.out.println("转换前输出：" + singlePerson.toString());
        }

        // 执行转换
        muninSession.getDictTransUtil().transResultCodeToMeaning(dataList);
        System.out.println("==========================分割线==========================");

        for (Person singlePerson : dataList) {
            System.out.println("转换后输出：" + singlePerson.toString());
        }
```

测试数据集

```java
    private static List<Person> createDataList () {
        Person p1 = new Person();
        p1.setType("1");
        p1.setSex("1");

        Person p2 = new Person();
        p2.setType("2");
        p2.setSex("2");

        List<Person> personList = new ArrayList<>();
        personList.add(p1);
        personList.add(p2);

        return personList;
    }
```

测试实体

```java
    /**
     * 人员类型编码
     */
    @MuninPoint(dictCode = "type", overTransCopyTo = "typeName")
    private String type;

    /**
     * 人员类型名称
     */
    private String typeName;

    /**
     * 性别编码
     */
    @MuninPoint(dictCode = "sex", overTransCopyTo = "sexName")
    private String sex;

    /**
     * 性别名称
     */
    private String sexName;
```

测试输出效果

```java
转换前输出：Person(type=1, typeName=null, sex=1, sexName=null)
转换前输出：Person(type=2, typeName=null, sex=2, sexName=null)
==========================分割线==========================
转换后输出：Person(type=1, typeName=类型1, sex=1, sexName=男性)
转换后输出：Person(type=2, typeName=类型2, sex=2, sexName=女性)
```

# 扯点没用的

## Gravel（石子）命名由来

一只乌鸦口渴了，它在低空盘旋着找水喝。找了很久，它才发现不远处有一个水瓶，便高兴地飞了过去，稳稳地停在水瓶口，准备痛快地喝水了。可是，水瓶里水太少了，瓶口又小，瓶颈又长，乌鸦的嘴无论如何也够不着水。这可怎么办呢？

乌鸦想，把水瓶撞倒，就可以喝到水了。于是，它从高空往下冲，猛烈撞击水瓶。可是水瓶太重了，乌鸦用尽全身的力气，水瓶仍然纹丝不动。
乌鸦一气之下，从不远处叼来一块石子，朝着水瓶砸下去。它本想把水瓶砸坏之后饮水，没想到石子不偏不倚，“扑通”一声正好落进了水瓶里。

乌鸦飞下去，看到水瓶一点儿都没破。细心的乌鸦发现，石子沉入瓶底，里面的水好像比原来高了一些。

“有办法了，这下我能喝到水了。”乌鸦非常高兴，它“哇哇”大叫着开始行动起来。它叼来许多石子，把它们一块一块地投到水瓶里。随着石子的增多，水瓶里的水也一点儿一点儿地慢慢向上升……

终于，水瓶里的水快升到瓶口了，而乌鸦总算可以喝到水了。他站在水瓶口，喝着甘甜可口的水，心里是那么痛快、舒畅

(公元前6世纪，古希腊寓言家伊索，通过流传的民间故事，加上自己的一些独特的经历和写作经验，再经过加工创作了具有讽刺性质的动物故事，为了教人为人处世和做人的道理，因此创作了乌鸦喝水这个故事)

