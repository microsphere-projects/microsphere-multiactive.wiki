# ZoneAttachmentPreRegistrationHandler

**Type:** `Class` | **Module:** `microsphere-multiactive-netflix` | **Package:** `io.microsphere.multiple.active.zone.netflix.eureka` | **Since:** `1.0.0`

> **Source:** [`microsphere-multiactive-netflix/src/main/java/io/microsphere/multiple/active/zone/netflix/eureka/ZoneAttachmentPreRegistrationHandler.java`](https://github.com/microsphere-projects/microsphere-multiactive/blob/main/microsphere-multiactive-netflix/src/main/java/io/microsphere/multiple/active/zone/netflix/eureka/ZoneAttachmentPreRegistrationHandler.java)

## Overview

Eureka `PreRegistrationHandler` to attach zone.

### Declaration

```java
public class ZoneAttachmentPreRegistrationHandler implements PreRegistrationHandler
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.10-SNAPSHOT`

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
    <artifactId>microsphere-multiactive-netflix</artifactId>
    <version>${microsphere-multiactive.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-multiactive-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-multiactive#getting-started) guide.

### Import

```java
import io.microsphere.multiple.active.zone.netflix.eureka.ZoneAttachmentPreRegistrationHandler;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `beforeRegistration` |  |

## See Also

- `AbstractDiscoveryClientOptionalArgs`

---

*This documentation was auto-generated from the source code of [microsphere-multiactive](https://github.com/microsphere-projects/microsphere-multiactive).*
