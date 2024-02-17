List of issues and how to resolve

## Connection Failures
One of the most common issues you may encounter is a failure to establish a connection to the database. This could be due to a variety of reasons, such as incorrect connection details or a network issue.

```
try {
    // Establish connection
    Connection conn = DriverManager.getConnection('jdbc:mysql://localhost/test', 'user', 'wrongpassword');
} catch (SQLException e) {
    // Handle exception
    System.out.println('Could not establish a connection.');
    e.printStackTrace();
}

# Output:
# 'Could not establish a connection.'
# java.sql.SQLException: Access denied for user 'user'@'localhost' (using password: YES)

```

In this example, we’re trying to establish a connection with an incorrect password. As a result, a SQLException is thrown. Always ensure you have the correct connection details and that the database is accessible from your application.



## SQL Exceptions

Another common issue is encountering SQL exceptions. These exceptions are thrown when there’s an error in your SQL code.


```java
try {
    // Execute query
    Statement stmt = conn.createStatement();
    ResultSet rs = stmt.executeQuery('SELECT * FROM non_existent_table');
} catch (SQLException e) {
    // Handle exception
    System.out.println('Could not execute query.');
    e.printStackTrace();
}

# Output:
# 'Could not execute query.'
# java.sql.SQLSyntaxErrorException: Table 'test.non_existent_table' doesn't exist

```
In this example, we’re trying to execute a query on a table that doesn’t exist. As a result, a SQLSyntaxErrorException is thrown. Always ensure your SQL code is correct and that the tables and columns you’re referencing exist in the database.


## Other Considerations
When using JDBC, it’s also important to consider the performance of your application. Executing SQL queries can be expensive, so it’s crucial to optimize your queries as much as possible. Also, always close your ResultSet, Statement, and Connection objects when you’re done with them to free up resources.

```java
// Close resources
rs.close();
stmt.close();
conn.close();

```

In this example, we’re closing the ResultSet, Statement, and Connection objects. This is a good practice to follow to prevent resource leaks in your application.
