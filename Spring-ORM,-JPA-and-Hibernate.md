
## XML Config

  ### DataSource
    * First we are going to setup data source (i.e., configuring data base), add required XML namespaces(xmlns) for the 
      tags we are going to use.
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

  ### SessionFactory
    * This bean is used to create connection with the data base using the 'dataSource' bean that we just configured.
    * I'm going to implement 'LocalSessionFactoryBean' class in this bean from the Spring-ORM.jar .
      
      <bean id="sessionFactory" class="org.springframework.orm.hibernate5.LocalSessionFactoryBean">
		<property name="dataSource" ref="dataSource" />
		<property name="packagesToScan">
			<list>
				<value>base_package_name</value>
			</list>
		</property>
		<property name="hibernateProperties">

			<props>

				<prop key="hibernate.dialect">org.hibernate.dialect.Your_DataBase_Dialect</prop>
				<prop key="hibernate.show_sql">true</prop>
				<prop key="hibernate.format_sql">true</prop>
                                <prop key="hibernate.hbm2ddl.auto">update</prop>
			</props>

		</property>
      </bean>

    * The 'dataSource' property is referring to the 'dataSource' bean that we configured earlier. SessionFactory will use 
      this to establish connection with the data base.
    * The next property is 'packagesToSacn', we specify the packages where the '@Entity' annotated classes are declared. 
      @Entity annotation specifies the class is a persistence eligible POJO.
    * So after this, the application has established the connection with the data base and Spring ORM starts to map the 
      data base with the @Entity annotated classes. This mapping is supported by the Hibernate framework, so is the next 
      property. 'hibernateProperties' are wrapped in the 'java.util.properties' using '<props>' tag.
      1. hibernate.dialect -> Specifies the DDL type to be used for automatic DDL generation by hibernate. Dialect classes 
           that can be used are in 'Hibernate-Core.jar'. So before configuring hibernate we should make sure Hibernate 
           supports the data base we have selected.