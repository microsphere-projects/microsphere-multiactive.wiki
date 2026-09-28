# HttpUtils

**Type:** `Class` | **Module:** `microsphere-multiactive-commons` | **Package:** `io.microsphere.multiple.active.zone` | **Since:** `1.0.0`

> **Source:** [`microsphere-multiactive-commons/src/main/java/io/microsphere/multiple/active/zone/HttpUtils.java`](https://github.com/microsphere-projects/microsphere-multiactive/blob/main/microsphere-multiactive-commons/src/main/java/io/microsphere/multiple/active/zone/HttpUtils.java)

## Overview

The utilities class for simple http request.

### Declaration

```java
public abstract class HttpUtils
```

**Author:** Walklown

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.14-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-multiactive-commons</artifactId>
    <version>${microsphere-multiactive.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-multiactive-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-multiactive#getting-started) guide.

### Import

```java
import io.microsphere.multiple.active.zone.HttpUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `doGet` | Retrieve a representation by doing a GET on the specified URL. The response (if any) is returned. |

### Method Details

#### `doGet`

```java
public static String doGet(String url, int timeout)
```

Retrieve a representation by doing a GET on the specified URL. The response (if any) is returned.

---

*This documentation was auto-generated from the source code of [microsphere-multiactive](https://github.com/microsphere-projects/microsphere-multiactive).*
