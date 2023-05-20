## Features by Role ##

| | **probeuser** | **poweruser** | **poweruserplus** | **manager** |
|:--|:--------------|:--------------|:------------------|:------------|
| **Context: list** | X | X | X | X |
| **Context: status**                          | X | X | X | X |
| **Context: view servlets**                 | X | X | X | X |
| **Context: view servlet mappings** | X | X | X | X |
| **Context: view filters**                   | X | X | X | X |
| **Context: view filter mappings**   | X | X | X | X |
| **Context: list attributes**             | X | X | X | X |
| **Context: remove attributes**           |   | X | X | X |
| **Context: start**                     |   | X | X | X |
| **Context: stop**                      |   | X | X | X |
| **Context: view web.xml**                    |   | X | X | X |
| **Context: view context.xml**            |   |   |   | X |
| **Context: deploy**                          |   |   |   | X |
| **Context: undeploy**                  |   |   |   | X |
| **Session: list**                              | X | X | X | X |
| **Session: list attributes**             | X | X | X | X |
| **Session: search attributes**               | X | X | X | X |
| **Session: remove attributes**                 |   | X | X | X |
| **Session: view last-accessed IP**     | X | X | X | X |
| **Session: expire single**               |   | X | X | X |
| **Session: expire multiple**                   |   | X | X | X |
| **JSP: list**                                      |   | X | X | X |
| **JSP: view source**                             |   | X | X | X |
| **JSP: view servlet source**             |   | X | X | X |
| **JSP: compile single**                          |   | X | X | X |
| **JSP: compile multiple**                          |   | X | X | X |
| **JSP: compile all on deployment**           |   |   |   | X |
| **JSP: discard all compiled**                      |   |   |   | X |
| **Data Source: list**                  | X | X | X | X |
| **Data Source: group by JDBC URL**     | X | X | X | X |
| **Data Source: status**                | X | X | X | X |
| **Data Source: reset**                 |   | X | X | X |
| **Data Source: test**                  |   |   | X | X |
| **Data Source: view query history**    |   |   | X | X |
| **Data Source: execute SQL**           |   |   | X | X |
| **Log: list**                                      | X | X | X | X |
| **Log: tail in real-time**                         | X | X | X | X |
| **Log: download**                                  | X | X | X | X |
| **Log: change level**                  |   |   |   | X |
| **Thread: list**                                | X | X | X | X |
| **Thread: list pools**                 | X | X | X | X |
| **Thread: view execution stack**       |   | X | X | X |
| **Thread: kill**                                |   |   |   | X |
| **Connector: status**                      | X | X | X | X |
| **Connector: real-time usage charts**  | X | X | X | X |
| **Cluster: status**                    | X | X | X | X |
| **Cluster: real-time traffic charts**  | X | X | X | X |
| **JVM: real-time memory usage charts**           | X | X | X | X |
| **JVM: status**                        | X | X | X | X |
| **JVM: advise GC**                     |   |   |   | X |
| **Java Service Wrapper: status**       | X | X | X | X |
| **Java Service Wrapper: restart JVM**  |   |   |   | X |
| **System: overview**                          | X | X | X | X |
| **System: properties**                    | X | X | X | X |
| **System: OS details**                 |   |   |   | X |
| **Quick Check: execute**                        |   |   |   | X |

To find out when these features were added, please refer to the [[Changelogs]].

---

## Compatibility ##

### Servers ###
  * Apache Tomcat 8.5
  * Apache Tomcat 9.0
  * Apache Tomcat 10.1 (in-progress)
  * Apache Tomcat 11.0 (in-progress)
  * JBoss 3.x
  * JBoss 4.x
  * JBoss 5.x
  * JBoss 6.x (partial)
  * JBoss 7.x (partial)
  * SpringSource tc Server 2.0
  * VMware vFabric tc Server 2.x

### Data Sources (non-XA) ###
  * C3P0
  * DBCP
  * DBCP2
  * HikariCP
  * Oracle
  * Oracle UCP
  * Tomcat-jdbc
  * Vibur-dbcp

### Logs ###
  * Catalina Logger
  * Commons Logger
  * JDK (java.util.logging)
  * log4j and log4j2
  * logback 1.2 and 1.3
  * slf4jlogback (tomcat juli replacement) for 1.2 and 1.3

---

## Internationalization ##
  * Brazilian Portuguese
  * English
  * French
  * German
  * Japanese
  * Russian
  * Spanish