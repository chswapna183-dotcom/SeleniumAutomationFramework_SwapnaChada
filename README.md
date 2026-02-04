# Selenium Test Automation Framework (Java + TestNG)

Sample Selenium 4 test automation framework using:

- Java (Maven)
- TestNG
- Selenium 4
- Page Object Model (POM)
- WebDriverManager

## Prerequisites

- JDK 17+ (the project compiles with `maven.compiler.release=17`)
- Maven 3.9+
- Chrome/Firefox/Edge installed (depending on what you run)

## Project Structure

- `src/test/java/org/example/base/BaseTest.java` – driver setup/teardown (ThreadLocal WebDriver)
- `src/main/java/org/example/pages/LoginPage.java` – sample page object
- `src/test/java/org/example/tests/LoginTest.java` – sample TestNG test
- `src/test/resources/pages/login.html` – local sample login page used by the test
- `testng.xml` – TestNG suite + parameters

## Running Tests

This project is configured to run the TestNG suite from `testng.xml`.

```bash
mvn test
```

### Switching browser/headless

Edit `testng.xml`:

```xml
<parameter name="browser" value="chrome"/>
<parameter name="headless" value="false"/>
```

Supported browsers: `chrome`, `firefox`, `edge`.

## Notes

- The sample test opens a local HTML page from `src/test/resources`, so it runs without any external site.
- If IntelliJ shows unresolved imports, reload Maven projects and ensure the Project SDK is set to JDK 17+.

## CI

GitHub Actions workflow: `.github/workflows/ci.yml` (runs `mvn test` with `-Dheadless=true`).

## Git (optional)

If you want to commit and push to a remote repository:

```bash
git status
git add .
git commit -m "Initial Selenium framework"
git branch --show-current
git remote add origin <your-repo-url>
git push -u origin <your-branch>
```
