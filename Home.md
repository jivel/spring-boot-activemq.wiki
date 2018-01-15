Welcome to the spring-boot-activemq wiki!

**1.** Install Apache ActiveMQ(you can make use of ActiveMQ embedded).

[Getting Started](http://activemq.apache.org/getting-started.html)

**2.** Configure schedulerSupport attribute to true in the Xml Configuration (**schedulerSupport="true"**). 

![Configure scheduler support](https://github.com/jivel/spring-boot-activemq/blob/master/images/3.-%20Configure%20schedulerSupport%20attribute%20to%20true.png)

**3.** Start ActiveMQ

![Start ActiveMQ](https://github.com/jivel/spring-boot-activemq/blob/master/images/1.-%20Start.png)

**4.** Start Spring Boot Application

**5.** See the scheduled panel

[scheduled](http://127.0.0.1:8161/admin/scheduled.jsp)
![scheduled](https://github.com/jivel/spring-boot-activemq/blob/master/images/4.-%20See%20the%20scheduled%20panel.png)

**6.** See the queue panel. After the time in milliseconds, configured; that  message will be delivered by the broker

[Queues](http://127.0.0.1:8161/admin/queues.jsp)

![Queues](https://github.com/jivel/spring-boot-activemq/blob/master/images/5.-%20See%20the%20queue%20panel.png)