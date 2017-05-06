# JdbcTemplate 

Обертка над JDBC. Позволяет не думать о Conntection и проверяемых SQLExcpetions.

* DataSource - интерфейс. Такого типа объекты принимает JdbcTemplate в конструкторе

* DriverManagerDataSource - самая простая реализация DataSource.

* NamedParameterJdbcTemplate - позволяет использовать именованные параметры в запросах.
