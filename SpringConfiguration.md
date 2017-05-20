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
## JavaBased-конфигурация

## AnnotationBased-конфигурация

## JavaBased+AnnotationBased