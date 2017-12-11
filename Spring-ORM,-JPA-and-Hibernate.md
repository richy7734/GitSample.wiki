
## XML Config

  ### DataSource
    * First we are going to setup data source (i.e., configuring data base)
    * Create a bean with name "dataSource" and implement any DataSource class, I'm going to use "BasicDataSources" class 
      from "Commons-dbcp2.jar" 

      <bean id="dataSource" class="org.apache.commons.dbcp2.BasicDataSource">
		<property name="driverClassName" value="org.h2.Driver"></property>
		<property name="url" value="jdbc:h2:tcp://localhost/~/test7"></property>
		<property name="username" value="sa7"></property>
		<property name="password" value=""></property>
      </bean>

    * Since dataSource is a bean it is stored in IOC container which and can be referred or autowired (@Autowire) anywhere 
      throughout the application.
    * Now this bean is an implementation of the class specified in the class attribute. The "<property>" represents the 
      setter methods in the class specified. For example if 'name="driverClassName" ' then a setter method 
      'setDriverClassName()' is invoked with 'value="org.h2.Driver"' being argument to the setter method.
    * The properties defined are the basic properties required for basic database connectivity similar to simple JDBC 
      connection.