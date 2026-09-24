# MySQL and JDBC 🗄️

This page shows how to install MySQL and MySQL Workbench, create a
database, and connect to it from a Java program using JDBC. The examples
live in the `11-JDBC` folder.

[[Home]] · [[Swing GUI]] · **MySQL and JDBC**

---

## 1. How the pieces fit together

```
Your Java program  →  JDBC API  →  MySQL Connector/J (.jar)  →  MySQL Server
                                                                     ↑
                                              MySQL Workbench (a visual client
                                              you use to manage the same server)
```

| Piece | What it is |
|---|---|
| **MySQL Server** | The database engine. It runs in the background and stores your data. |
| **MySQL Workbench** | A visual tool for creating databases and tables and running SQL. It is *not* what your Java program connects to. |
| **JDBC** | Java's standard API for talking to databases (`java.sql`). It is part of the JDK. |
| **Connector/J** | The MySQL-specific JDBC driver. A `.jar` file you download separately. |

> **Note:** SQL Server Management Studio (SSMS) is for Microsoft SQL Server,
> not MySQL. It cannot connect to a MySQL database.

## 2. Install MySQL Server and Workbench (Windows)

1. Go to **https://dev.mysql.com/downloads/installer/** and download the
   **MySQL Installer** (the larger "full" installer is easier because it
   works offline). You can skip the Oracle sign-in with
   **No thanks, just start my download**.
2. Run it and choose **Custom** as the setup type.
3. Add these products to the install list: **MySQL Server** and
   **MySQL Workbench**. Click **Next**, then **Execute**.
4. In the configuration screens, use these choices:
   - **Config Type:** Development Computer
   - **Port:** 3306 (leave as is)
   - **Authentication Method:** Use Strong Password Encryption (recommended)
   - **Root password:** choose one and **write it down**. You will need it
     in your Java code.
   - **Windows Service:** keep "Start the MySQL Server at System Startup"
     ticked
5. Finish the installer.

## 3. Connect with MySQL Workbench

1. Open **MySQL Workbench**.
2. Click the **Local instance MySQL** connection on the home screen.
3. Enter your root password. You should see an editor window open.

If the connection fails, the server may not be running. Press
**Windows + R**, type `services.msc`, find **MySQL** (for example
`MySQL80`), and click **Start** if it is stopped.

## 4. Create the database and table

In Workbench, open a new query tab and run:

```sql
CREATE DATABASE student_db;
USE student_db;

CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    course VARCHAR(50)
);
```

Click the lightning-bolt icon (or press **Ctrl + Enter**) to execute.
To check it worked:

```sql
INSERT INTO students (name, age, course)
VALUES ('Test Student', 20, 'Computer Science');

SELECT * FROM students;
```

You should see one row. In the left panel, right-click **Schemas** and
choose **Refresh All** if `student_db` doesn't appear.

## 5. Download the JDBC driver (Connector/J)

1. Go to **https://dev.mysql.com/downloads/connector/j/**.
2. Under **Select Operating System**, choose **Platform Independent**.
3. Download the **ZIP archive** and extract it.
4. Inside, find the file named `mysql-connector-j-<version>.jar`.
   (Ignore any `-sources` jar.)
5. Copy that `.jar` into the `11-JDBC` folder, next to the `.java` files.

Your folder should look like this:

```
11-JDBC/
├── JdbcConnectionDemo.java
├── InsertRecord.java
└── mysql-connector-j-<version>.jar
```

> The jar is deliberately **not** stored in this repository. Each student
> downloads it themselves.

## 6. Your first JDBC program

Save as `JdbcConnectionDemo.java`:

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class JdbcConnectionDemo {

    static final String URL = "jdbc:mysql://localhost:3306/student_db";
    static final String USER = "root";
    static final String PASSWORD = "your_password";   // change this

    public static void main(String[] args) {
        // try-with-resources closes the connection automatically
        try (Connection connection = DriverManager.getConnection(URL, USER, PASSWORD)) {
            System.out.println("Connected to the database successfully!");
        } catch (SQLException e) {
            System.out.println("Failed to connect to the database.");
            e.printStackTrace();
        }
    }
}
```

Replace `your_password` with the root password you chose in Section 2.

**Understanding the URL**

```
jdbc:mysql://localhost:3306/student_db
│    │      │         │    └─ database name
│    │      │         └────── port
│    │      └──────────────── server address (your own computer)
│    └─────────────────────── database type
└──────────────────────────── protocol
```

## 7. Compile and run (the classpath)

Compile as usual:

```powershell
javac JdbcConnectionDemo.java
```

Run with the driver on the **classpath**:

**Windows (PowerShell or Command Prompt):**

```powershell
java -cp ".;mysql-connector-j-<version>.jar" JdbcConnectionDemo
```

**Mac / Linux:**

```bash
java -cp ".:mysql-connector-j-<version>.jar" JdbcConnectionDemo
```

Replace `<version>` with the real number in your jar's file name. Keep the
quotes in PowerShell, otherwise the `;` breaks the command.

Expected output:

```
Connected to the database successfully!
```

**Why is `-cp` needed?**

The `-cp` (classpath) option tells Java *where to look* for classes. The
driver lives inside the jar, and Java does not search your folder for jars
on its own. The `.` means "also look in the current folder" (for your own
compiled classes). Windows separates entries with `;` and Mac/Linux with `:`.

**Three things that are easy to get wrong**

- Use the **real** jar name. Placeholders like `x.x.x` will not work.
- `javac` takes a file name (`JdbcConnectionDemo.java`), but `java` takes a
  **class name** (`JdbcConnectionDemo`). Do not write `.\` or `.java` or
  `.class` after `java`.
- You must include `-cp` **every time** you run, not only the first time.

**Shortcuts**

Wildcard (no version number to type):

```powershell
java -cp ".;*" JdbcConnectionDemo
```

Or create a `run.bat` file in the folder:

```bat
@echo off
javac -cp ".;*" %1.java
java -cp ".;*" %1
```

Then run any program with `.\run.bat InsertRecord`.

## 8. Inserting data with PreparedStatement

```java
String sql = "INSERT INTO students (name, age, course) VALUES (?, ?, ?)";

try (Connection con = DriverManager.getConnection(URL, USER, PASSWORD);
     PreparedStatement stmt = con.prepareStatement(sql)) {

    stmt.setString(1, "Meera Joseph");   // parameter numbers start at 1
    stmt.setInt(2, 21);
    stmt.setString(3, "Computer Science");

    int rows = stmt.executeUpdate();
    System.out.println(rows + " row(s) inserted.");
}
```

Always use `?` placeholders instead of joining strings together. This
prevents **SQL injection**, where a user types SQL code into an input field.

Check the result in Workbench with `SELECT * FROM students;`.

## 9. Optional: loading the driver by name

Older tutorials write this before connecting:

```java
Class.forName("com.mysql.cj.jdbc.Driver");
```

Modern Java finds the driver automatically, so this line is **not required**.
It is still worth recognizing, and it gives a clearer error
(`ClassNotFoundException`) if the jar is missing from the classpath.
The string is a *class name*, not the jar's location. You still need `-cp`.

## 10. Using an IDE instead

Add the jar to the project once, then just click **Run**.

| IDE | How |
|---|---|
| **IntelliJ IDEA** | *File → Project Structure → Libraries → + → Java*, choose the jar. |
| **Eclipse** | Right-click the project → *Build Path → Add External Archives*, choose the jar. |
| **VS Code** | In the *Java Projects* panel, open *Referenced Libraries* and click **+**, then choose the jar. |

## 11. Protect your password

- Never commit your real password to GitHub. Keep `your_password` in files
  you share.
- Safer option: read it from an environment variable.

```java
static final String PASSWORD = System.getenv("DB_PASSWORD");
```

Set it in PowerShell before running:

```powershell
$env:DB_PASSWORD = "your_real_password"
java -cp ".;mysql-connector-j-<version>.jar" JdbcConnectionDemo
```

## 12. Troubleshooting

| Error message | Cause and fix |
|---|---|
| `No suitable driver found for jdbc:mysql://...` | The jar is not on the classpath. Add `-cp` with the real jar name, and make sure the jar is in the folder. |
| `ClassNotFoundException: com.mysql.cj.jdbc.Driver` | Same cause, when using `Class.forName`. |
| `Access denied for user 'root'@'localhost'` | Wrong password in the code. Use the root password from installation. |
| `Communications link failure` / `Connection refused` | MySQL server is not running or the port is wrong. Start it from `services.msc`. |
| `Unknown database 'student_db'` | Run `CREATE DATABASE student_db;` in Workbench. |
| `Table 'student_db.students' doesn't exist` | Run the `CREATE TABLE` statement from Section 4. |
| `Public Key Retrieval is not allowed` | Add `?allowPublicKeyRetrieval=true` to the end of the URL. |
| `Could not find or load main class` | Run `java ClassName`, from the folder holding the `.class` file. No `.java` or `.\`. |
| `file not found: X.java` when compiling | You are in the wrong folder. Use `dir` to check, then `cd` into the right one. |
| `'mysql' is not recognized` (command line) | Use Workbench, or add `C:\Program Files\MySQL\MySQL Server 8.x\bin` to `Path`. |

## 13. Mac and Linux install (short)

```bash
# macOS (Homebrew)
brew install mysql
brew services start mysql

# Ubuntu / Debian
sudo apt update
sudo apt install mysql-server
sudo systemctl start mysql
```

Then set the root password with `sudo mysql_secure_installation` and
download Workbench from https://dev.mysql.com/downloads/workbench/.
On Ubuntu, the root account may use socket authentication by default. If
Java gets `Access denied`, create a separate user:

```sql
CREATE USER 'student'@'localhost' IDENTIFIED BY 'choose_a_password';
GRANT ALL PRIVILEGES ON student_db.* TO 'student'@'localhost';
```

and use `student` as `USER` in your code.

## 14. Next steps

- Run `InsertRecord.java` and add students through the menu.
- Practice: read all rows with `SELECT` and a `ResultSet`, then update and
  delete records.
- Capstone: connect the login form from `10-GUI` to the database.