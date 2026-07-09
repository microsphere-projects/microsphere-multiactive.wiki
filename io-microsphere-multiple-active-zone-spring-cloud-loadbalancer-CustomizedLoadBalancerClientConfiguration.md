# CustomizedLoadBalancerClientConfiguration

**Type:** `Class` | **Module:** `microsphere-multiactive-spring-cloud` | **Package:** `io.microsphere.multiple.active.zone.spring.cloud.loadbalancer` | **Since:** `1.0.0`

> **Source:** [`microsphere-multiactive-spring-cloud/src/main/java/io/microsphere/multiple/active/zone/spring/cloud/loadbalancer/CustomizedLoadBalancerClientConfiguration.java`](https://github.com/microsphere-projects/microsphere-multiactive/blob/main/microsphere-multiactive-spring-cloud/src/main/java/io/microsphere/multiple/active/zone/spring/cloud/loadbalancer/CustomizedLoadBalancerClientConfiguration.java)

## Overview

Customized `LoadBalancerClients`. Provides some customized implementations of `ServiceInstanceListSupplier`.

### Declaration

```java
public class CustomizedLoadBalancerClientConfiguration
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
    <artifactId>microsphere-multiactive-spring-cloud</artifactId>
    <version>${microsphere-multiactive.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-multiactive-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-multiactive#getting-started) guide.

### Import

```java
import io.microsphere.multiple.active.zone.spring.cloud.loadbalancer.CustomizedLoadBalancerClientConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `optimizedZonePreferenceDiscoveryClientServiceInstanceListSupplier` |  |
| `optimizedZonePreferenceServiceInstanceListSupplier` |  |
| `zonePreferenceFilter` |  |
| `matches` |  |

## See Also

- `Configuration`
- `ZonePreferenceServiceInstanceListSupplier`
- `LoadBalancerClients`
- `LoadBalancerClientConfiguration`

---

*This documentation was auto-generated from the source code of [microsphere-multiactive](https://github.com/microsphere-projects/microsphere-multiactive).*
