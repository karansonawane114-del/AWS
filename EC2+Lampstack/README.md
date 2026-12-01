# LAMP Stack on AWS EC2

A hands-on walkthrough for building a working **LAMP** stack (Linux, Apache, MySQL/MariaDB, PHP) on an AWS EC2 instance, from launching the server to a web form that saves data into a database.

The same steps are shown on **Ubuntu** and **Amazon Linux 2023** side by side. Only the package names and service names differ.

## What you will build

- A web server (Apache) serving PHP pages
- A database (MySQL on Ubuntu, MariaDB on Amazon Linux) with a `students` table
- A PHP page that reads from the database
- A web form that writes new records to the database

## Architecture

```mermaid
flowchart LR
    B[Browser] -->|HTTP :80| A[Apache]
    subgraph EC2["Single EC2 instance (Linux)"]
        A -->|.php files| P[PHP]
        P -->|SQL| D[(MySQL / MariaDB)]
    end
    D --> P --> A --> B
```

| Layer | Role |
| --- | --- |
| **Linux** | Operating system, the base layer of the server |
| **Apache** | HTTP web server that receives requests and serves files |
| **MySQL / MariaDB** | Relational database that stores application data |
| **PHP** | Server-side language that runs the logic, queries the database and generates HTML |

### How a request flows

1. The browser sends an HTTP request to the server.
2. Apache receives it on Linux and passes any `.php` file to PHP.
3. PHP runs the code, reads or writes data in the database, and builds the response (HTML).
4. Apache sends the finished page back to the browser.

## Prerequisites

- An AWS account
- Basic comfort with an SSH terminal
- A key pair for SSH access to EC2

## Step 1: Launch the instances

Launch **two** EC2 instances, one Ubuntu and one Amazon Linux 2023, and follow the guide on both.

- **Security group:** open port **22 (SSH)** and port **80 (HTTP)**.
- **Login user** differs by OS: `ubuntu` on Ubuntu, `ec2-user` on Amazon Linux.
- Connect over SSH and confirm that `sudo` commands work.

## Step 2: Install LAMP

The steps are identical on both systems. Only the names change.

| | Ubuntu | Amazon Linux 2023 |
| --- | --- | --- |
| **Update** | `sudo apt update` | `sudo dnf update -y` |
| **Apache** | `sudo apt install -y apache2` | `sudo dnf install -y httpd` |
| **PHP** | `sudo apt install -y php libapache2-mod-php php-mysql` | `sudo dnf install -y php php-mysqlnd` |
| **Database** | `sudo apt install -y mysql-server` | `sudo dnf install -y mariadb105-server` |
| **Start services** | `sudo systemctl enable --now apache2 mysql` | `sudo systemctl enable --now httpd mariadb` |

## Step 3: Check Apache

Open `http://<public-ip>/` in a browser. You should see the default Apache page, which confirms the web server is running and port 80 is open.

## Step 4: Test PHP

```bash
echo "<?php phpinfo(); ?>" | sudo tee /var/www/html/info.php
```

Open `http://<public-ip>/info.php`. Apache saw a `.php` file, handed it to PHP, and PHP returned HTML.

Then **delete the file**, because it exposes server details:

```bash
sudo rm /var/www/html/info.php
```

## Step 5: Set up the database

Open the database shell:

```bash
sudo mysql
```

Create a database, a table and some rows:

```sql
CREATE DATABASE demo;
USE demo;
CREATE TABLE students (id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(50));
INSERT INTO students (name) VALUES ('Rahul'), ('Priya');
SELECT * FROM students;
```

A handy analogy: a **database** is a spreadsheet file, a **table** is a sheet, and a **row** is a record.

Then create a dedicated user for PHP to connect with:

```sql
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'Pass@123';
GRANT ALL ON demo.* TO 'appuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

> **Demo password only.** `Pass@123` is for learning. Choose a strong password for anything real, and update it in the PHP files below too.

## Step 6: Connect PHP to the database

Create `/var/www/html/index.php`:

```bash
sudo nano /var/www/html/index.php
```

```php
<?php
$conn = new mysqli("localhost", "appuser", "Pass@123", "demo");
if ($conn->connect_error) { die("Connection failed"); }

$result = $conn->query("SELECT name FROM students");
while ($row = $result->fetch_assoc()) {
    echo $row['name'] . "<br>";
}
?>
```

The page does three things: **connect, query, print**.

Open `http://<public-ip>/index.php`. When the browser shows Rahul and Priya, the whole stack is working. Insert a new row in MySQL, refresh the page, and it appears.

## Step 7: Web page with a form

Create `/var/www/html/form.php`:

```bash
sudo nano /var/www/html/form.php
```

```php
<?php
$conn = new mysqli("localhost", "appuser", "Pass@123", "demo");
if ($conn->connect_error) { die("Connection failed"); }

$message = "";
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $name = trim($_POST["name"]);
    if ($name != "") {
        $stmt = $conn->prepare("INSERT INTO students (name) VALUES (?)");
        $stmt->bind_param("s", $name);
        $stmt->execute();
        $message = "Saved: " . htmlspecialchars($name);
    } else {
        $message = "Please enter a name.";
    }
}
?>
<!DOCTYPE html>
<html>
<head><title>Student Form</title></head>
<body>
<h2>Add a Student</h2>
<form method="POST" action="form.php">
    <input type="text" name="name" placeholder="Enter name">
    <button type="submit">Submit</button>
</form>
<p><?php echo $message; ?></p>

<h3>All Students</h3>
<?php
$result = $conn->query("SELECT id, name FROM students");
while ($row = $result->fetch_assoc()) {
    echo $row["id"] . " - " . htmlspecialchars($row["name"]) . "<br>";
}
?>
</body>
</html>
```

Open `http://<public-ip>/form.php`, type a name and submit. It appears in the list right away.

The form uses a **prepared statement** (`prepare` and `bind_param`) to protect against SQL injection, and `htmlspecialchars` to protect against cross-site scripting (XSS).

### Verify in the database

```bash
sudo mysql -e "SELECT * FROM demo.students;"
```

The new row shows up here, which confirms the front end and the database are connected.

## Security notes

- Delete `info.php` once you have tested PHP.
- Replace the demo password `Pass@123` with a strong one.
- Only ports 22 and 80 are needed. Restrict SSH (port 22) to your own IP in the security group.
- The database should accept local connections only. Do not open port 3306.
- For anything public, add HTTPS (for example with Let's Encrypt).

## Project structure

```
.
├── README.md
├── index.php      # reads students from the database
├── form.php       # form that adds students
└── schema.sql     # database setup (optional, from Step 5)
```

## Tech stack

Linux (Ubuntu / Amazon Linux 2023) · Apache · MySQL / MariaDB · PHP · AWS EC2
