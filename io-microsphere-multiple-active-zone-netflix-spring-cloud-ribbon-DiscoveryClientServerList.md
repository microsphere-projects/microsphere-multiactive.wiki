# DiscoveryClientServerList

**Type:** `Class` | **Module:** `microsphere-multiactive-netflix` | **Package:** `io.microsphere.multiple.active.zone.netflix.spring.cloud.ribbon` | **Since:** `DiscoveryClient`

> **Source:** [`microsphere-multiactive-netflix/src/main/java/io/microsphere/multiple/active/zone/netflix/spring/cloud/ribbon/DiscoveryClientServerList.java`](https://github.com/microsphere-projects/microsphere-multiactive/blob/main/microsphere-multiactive-netflix/src/main/java/io/microsphere/multiple/active/zone/netflix/spring/cloud/ribbon/DiscoveryClientServerList.java)

## Overview

`ServerList` based on Spring Cloud `DiscoveryClient`

### Declaration

```java
public class DiscoveryClientServerList implements ServerList<DiscoveryClientServer>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `DiscoveryClient`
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
    <artifactId>microsphere-multiactive-netflix</artifactId>
    <version>${microsphere-multiactive.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-multiactive-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-multiactive#getting-started) guide.

### Import

```java
import io.microsphere.multiple.active.zone.netflix.spring.cloud.ribbon.DiscoveryClientServerList;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getInitialListOfServers` |  |
| `getUpdatedListOfServers` |  |

## See Also

- `DiscoveryClientServer`
- `ServerList`

---

*This documentation was auto-generated from the source code of [microsphere-multiactive](https://github.com/microsphere-projects/microsphere-multiactive).*
