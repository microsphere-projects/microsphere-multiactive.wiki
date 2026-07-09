# ConditionalOnAvailabilityZoneAvailable

**Type:** `Annotation` | **Module:** `microsphere-multiactive-spring-boot` | **Package:** `io.microsphere.multiple.active.zone.spring.boot.condition` | **Since:** `1.0.0`

> **Source:** [`microsphere-multiactive-spring-boot/src/main/java/io/microsphere/multiple/active/zone/spring/boot/condition/ConditionalOnAvailabilityZoneAvailable.java`](https://github.com/microsphere-projects/microsphere-multiactive/blob/main/microsphere-multiactive-spring-boot/src/main/java/io/microsphere/multiple/active/zone/spring/boot/condition/ConditionalOnAvailabilityZoneAvailable.java)

## Overview

`@Conditional` that checks if zone is enabled

### Declaration

```java
public @interface ConditionalOnAvailabilityZoneAvailable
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
    <artifactId>microsphere-multiactive-spring-boot</artifactId>
    <version>${microsphere-multiactive.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-multiactive-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-multiactive#getting-started) guide.

### Import

```java
import io.microsphere.multiple.active.zone.spring.boot.condition.ConditionalOnAvailabilityZoneAvailable;
```

## See Also

- `Conditional`

---

*This documentation was auto-generated from the source code of [microsphere-multiactive](https://github.com/microsphere-projects/microsphere-multiactive).*
