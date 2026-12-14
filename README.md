# ArticleManager: RSS Feed Reader
 
A Java Swing desktop application that imports news articles from an RSS feed (by default [Politico's Congress feed](https://rss.politico.com/congress.xml)), stores them in Microsoft SQL Server, and lets users browse, edit and export them.
 
## Features
 
- **RSS import** with a StAX parser: title, link, description, date, creator, contributors, content and images
- **Article management**: add, update and delete articles
- **People selection**: assign creators and contributors by drag and drop
- **XML export** of all articles with JAXB
- **Text editor** for article content, with print support
- **User accounts** with registration, login, salted SHA-256 password hashes and two roles
 
| Tab | Administrator | Registered user |
|---|:---:|:---:|
| Upload Articles (import from RSS, delete all) | ✓ | |
| Edit Articles | ✓ | ✓ |
| Save Articles (text editor) | ✓ | ✓ |
 
## Tech stack
 
- Java 20
- Swing (forms built with the NetBeans GUI Builder)
- Maven, multi-module
- Microsoft SQL Server (JDBC, stored procedures)
- JAXB and StAX
 
## Project structure
 
```
JavaProjectZero/
├── pom.xml            Parent POM
├── ArticleBase.sql    Database, tables, stored procedures and default admin
├── Utilities/         Files, passwords, XML, icons, messages, factories
├── Dao/               Model classes and repository (data access)
└── ArticleManager/    Swing UI and RSS parser (entry point)
```
 
The data layer sits behind the `Repository` interface. `RepositoryFactory` loads the implementation named in `repository.properties`.
 
## Getting started
 
### Prerequisites
 
- JDK 20 or newer
- Maven, or Apache NetBeans (which includes it)
- Microsoft SQL Server with SQL Server Authentication and TCP/IP enabled
 
### 1. Clone the repository
 
```bash
git clone https://github.com/Folni/Java.git
cd Java/JavaProjectZero
```
 
### 2. Create the database
 
Run `ArticleBase.sql` in SQL Server Management Studio, or with `sqlcmd`:
 
```bash
sqlcmd -S localhost -U sa -i ArticleBase.sql
```
 
### 3. Configure the connection
 
Edit `Dao/src/main/resources/config/db.properties`:
 
```properties
SERVER_NAME = localhost
DATABASE_NAME = ARTICLES
USER = your_user
PASSWORD = your_password
```
 
### 4. Build and run
 
```bash
mvn clean install
cd ArticleManager
mvn exec:java
```
 
In NetBeans, open `JavaProjectZero`, build the parent project, then run the `ArticleManager` module.
 
Run the application from the `ArticleManager` directory, because image and export paths are relative to it.
 
## Usage
 
### Log in
 
The SQL script creates a demo administrator:
 
| Username | Password |
|---|---|
| `admin` | `admin` |
 
To use a standard account, register through the **Register** tab. The default admin credentials are for local development only.
 
### Import articles
 
As an administrator, open **Upload Articles** and click **Upload**. **Delete all** removes every article from the database.
 
### Edit articles
 
Select a row to load it into the form, then use **Add**, **Update** or **Delete**.
 
- All fields are required, including the picture (`jpg`, `jpeg` or `png`).
- Dates use the ISO format, for example `2026-12-14T15:30:00`.
- Enter people as `Name Surname`. Separate contributors with a comma and a space.
- Right-click to open **Select people** or **Export**.
 
Export writes to `ArticleManager/src/main/resources/articlearchive.xml`.
 
### Text editor
 
In **Save Articles**, use **File → Open** to list articles, select one, edit its content and choose **File → Save**. **Save as** sends the text to the **Edit Articles** form.
 
## Troubleshooting
 
| Problem | Check |
|---|---|
| Cannot connect to the database | SQL Server is running, TCP/IP is enabled and `db.properties` is correct |
| Login failed for user | SQL Server Authentication is enabled and the account has access to `ARTICLES` |
| Images or export not found | The working directory is `ArticleManager` |
 
Claude finished the response
