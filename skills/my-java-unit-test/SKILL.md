---
name: my-java-unit-test
description: Convention and pattern for writing Java unit tests with JUnit 5 and Mockito. Use when creating, modifying, or reviewing unit test files in this project.
---

# Java Unit Test Pattern

## Test Method Naming

Format: `methodName_CaseSituation_ExpectReturnOrBehavior`

Examples:
- `UserAuth_validCredentials_returnAuthenticatedUserBean`
- `getContents_emptyFile_returnEmpty`
- `validateProfileWithDoctype_emptyProfile_returnFalse`

## Test Body Structure

Separate into 3 sections with comment blocks and a blank line after each:

```java
// human-readable description of what this test verifies
@Test
void methodName_caseSituation_expectBehavior() throws Exception {
    ///////////////
    // ARRANGE
    ///////////////

    // setup mocks, input data, expectations

    ///////////////
    // ACT
    ///////////////

    // call the method under test

    ///////////////
    // ASSERT
    ///////////////

    // assertions on return value
    // verify behavior (e.g., verify preparedStatement interactions)
}
```

## Human-Readable Comment

Add a comment above each `@Test` explaining what the test verifies in plain language:

```java
// ผู้ใช้ที่มี UID และ UCODE ถูกต้อง ควรได้รับ UserBean ที่ authenticated พร้อมข้อมูลครบถ้วน
@Test
void UserAuth_validCredentials_returnAuthenticatedUserBean() throws SQLException {
```

## Method Group Separator

```java
// --- UserAuth ---

// --- validateProfileWithDoctype ---
```

## Test Class Structure

```java
@ExtendWith(MockitoExtension.class)
class SomeClassTest {

    @Mock
    private SomeDependency dependency;

    private SomeClass someClass;

    @BeforeEach
    void setUp() {
        someClass = new SomeClass(dependency);
    }

    // --- methodName ---

    // human-readable description
    @Test
    void methodName_caseSituation_expectBehavior() {
        // ARRANGE / ACT / ASSERT
    }
}
```

## Assertions

- `assertEquals`, `assertTrue`, `assertFalse`, `assertNull`, `assertNotNull` for return values.
- `verify(mock).method(args)` to verify behavior (e.g., correct SQL parameters were set).
- `verifyNoInteractions(mock)` when a mock should not be called at all.

## Test Cases to Cover

For each method, cover at minimum:
1. Happy path (valid input, expected output)
2. Invalid/empty input (edge case, early return)
3. Not found in DB (no result)
4. Exception handling (DB error, null connection)
5. Resource cleanup (connection/statement closed in finally)

## Dependencies

- JUnit 5 (`org.junit.jupiter.api`)
- Mockito (`org.mockito`) — included via `spring-boot-starter-test`

## Log4j Warning Fix

Place `src/test/resources/log4j.properties`:

```properties
log4j.rootLogger=INFO, console

log4j.appender.console=org.apache.log4j.ConsoleAppender
log4j.appender.console.layout=org.apache.log4j.PatternLayout
log4j.appender.console.layout.ConversionPattern=%d{yyyy-MM-dd HH:mm:ss} %-5p [%t] %c - %m%n
```

## Coverage

JaCoCo plugin configured in pom.xml. Run:

```shell
mvn clean test
```

Report at: `target/site/jacoco/index.html`
