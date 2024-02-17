# JDBC IMPORTANT 

## easy set up for java jdbc code

```java
// Load JDBC driver
Class.forName('com.mysql.jdbc.Driver');

// Establish connection
Connection conn = DriverManager.getConnection('jdbc:mysql://localhost/test', 'user', 'password');

// Execute query
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery('SELECT * FROM table');
```
## Executing Queries and Retrieving Results

```java
// Execute query
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery('SELECT * FROM table');

// Process results
while (rs.next()) {
    String name = rs.getString('name');
    System.out.println(name);
}
```
## Advantages and Potential Pitfalls

The main advantage of using JDBC is its simplicity and direct control over the database. It allows you to execute any SQL query, providing you with the flexibility to interact with your database.

However, JDBC also has some potential pitfalls. One common issue is SQL injection, a security vulnerability that occurs when an attacker can insert malicious SQL code into your query. To mitigate this risk, always sanitize your inputs and use prepared statements

## Prepared statement
```java
// Prepare statement
String query = 'SELECT * FROM table WHERE id = ?';
PreparedStatement pstmt = conn.prepareStatement(query);

// Set parameter
pstmt.setInt(1, 10);

// Execute query
ResultSet rs = pstmt.executeQuery();

while (rs.next()) {
    String name = rs.getString('name');
    System.out.println(name);
}

# Output:
# 'John Doe'

```

## Handling transaction

```java
try {
    // Start transaction
    conn.setAutoCommit(false);

    // Execute statements
    Statement stmt = conn.createStatement();
    stmt.executeUpdate('INSERT INTO table VALUES (1, 'John')');
    stmt.executeUpdate('INSERT INTO table VALUES (2, 'Jane')');

    // Commit transaction
    conn.commit();
} catch (SQLException e) {
    // Rollback transaction
    conn.rollback();
}

```






