# Конфигурация Spring

Конфигурация Spring заключается в описании компонентов(бинов) и их связей.
## XML-конфигурация

* Медленная
* Используют, когда часто приходится переконфигурировать проект

Структура конфигурации:

Описывается bean, описываются параметры его конструктора, описываются связи.

```
<bean id="usersDaoTest" class="ru.itis.dao.impl.UsersDaoJdbcImpl">
            <constructor-arg ref="testDataSource"/>
</bean>
```

Здесь описан Bean с названием usersDaoTest, и с ним связывается (wired) бин testDataSource через конструктор.

* Работа с профилями
* Возможность описания специфичного dataSource

```
<jdbc:embedded-database id="testDataSource" type="H2" >
            <jdbc:script location="classpath:ru.itis.test.sql/group_user_schema.sql"/>
            <jdbc:script location="classpath:ru.itis.test.sql/group_user_data.sql"/>
</jdbc:embedded-database>
```

Для запуска XML-конфигурации используется ClassPathXmlApplicationContext.

## JavaBased-конфигурация

* Самая быстрая 
* Наиболее понятная

Создается класс конфигурации, это класс помеченный аннотацией @Configuration, которая говорит спрингу, что у нас это класс конфигурации.

В классе описываются методы с аннотацией @Bean. Такой аннотацией  помечаются фабричные методы, которые создают бин.

```
@Configuration
public class TestAppConfig {

    @Bean
    public UsersDaoJdbcImpl usersDao() {
        return new UsersDaoJdbcImpl(dataSource());
    }

    @Bean
    public DataSource dataSource() {
        return new
                EmbeddedDatabaseBuilder()
                .setType(EmbeddedDatabaseType.H2)
                .addScript("ru.itis.test.sql\\group_user_schema.sql")
                .addScript("ru.itis.test.sql\\group_user_data.sql")
                .build();
    }
}
```

Здесь описаны два бина:  dataSource и usersDao.

Для запуска XML-конфигурации используется AnnotationConfigApplicationContext. 

## AnnotationBased-конфигурация

* Позволяет сделать архитектуру системы максимально чистой.
* Задача такой конфигурации самой найти все зависимости, и автоматически связать.

Каждый класс, экземпляры которого могут быть бинами, помечаются аннотацией @Component. 
В классе конфигурации ставится аннотация @ComponentScan с указанием пакетов, где следует спрингу искать все компоненты.

Если класс A зависит от класса B, и нам необходимо получить объект класса A с зависимостью на B, это можно сделать следующим образом, используя очень слабую связь:

```
@Component
class A {

	@Autowired
	private C c;
}

@Component
class B  implements C {
	
}
```

Таким образом, спринг создаст бин класса B, потому что он помечен как @Component, далее, он создаст бин класса A потому что он помечен как @Component. Далее, просканировав класс A на наличие аннотации, он увидит связь на C, потому что стоит аннотация @Autowired. Он увидит, что B подходит под тип C, и автоматически заинджектит бин B в бин A.

* Работает только тогда, когда у каждой связи только ОДИН КАНДИДАТ.

## JavaBased+AnnotationBased

* Используется, когда у нас нет доступа к классам, бины которых мы хотим создать автоматически.

```
@Configuration
@ComponentScan("ru.itis")
@PropertySource("ru.itis/db.properties")
public class AppConfig {

    @Autowired
    Environment environment;

    @Bean
    public DataSource dataSource() {
        DriverManagerDataSource dataSource = new DriverManagerDataSource();
        dataSource.setUrl(environment.getProperty("jdbc.url"));
        dataSource.setUsername(environment.getProperty("jdbc.name"));
        dataSource.setPassword(environment.getProperty("jdbc.password"));
        dataSource.setDriverClassName(environment.getProperty("jdbc.driver"));
        return dataSource;
    }
}
```

Мы не можем пометить DriverManagerDataSource как @Component, поэтому создали для него фабричный метод.

* Доразобрать
1. Qualifier
2. Профили в SpringConfig
3. Совмещение конфигураций