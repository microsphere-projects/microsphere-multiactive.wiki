# Microsphere Multiactive - API Documentation

Welcome to the **Microsphere Multiactive** wiki! This documentation is auto-generated from the project source code and provides detailed information about each Java component.

## Project Information

- **Current Version:** `0.2.14-SNAPSHOT`
- **Java Compatibility:** Java 17, Java 21, Java 25
- **License:** Apache License 2.0
- **Repository:** [microsphere-projects/microsphere-multiactive](https://github.com/microsphere-projects/microsphere-multiactive)

## Modules

### microsphere-multiactive-aws

**`io.microsphere.multiple.active.zone.spring.aws`**

- 📦 [Ec2AvailabilityZoneEndpointZoneLocator](io-microsphere-multiple-active-zone-spring-aws-Ec2AvailabilityZoneEndpointZoneLocator) - Class - Since 1.0.0
- 📦 [EcsContainerMetadataFileZoneLocator](io-microsphere-multiple-active-zone-spring-aws-EcsContainerMetadataFileZoneLocator) - Class - Since 1.0.0
- 📦 [EcsTaskMetadataEndpointV4ZoneLocator](io-microsphere-multiple-active-zone-spring-aws-EcsTaskMetadataEndpointV4ZoneLocator) - Class - Since 1.0.0

### microsphere-multiactive-commons

**`io.microsphere.multiple.active.zone`**

- 📦 [HttpUtils](io-microsphere-multiple-active-zone-HttpUtils) - Class - Since 1.0.0
- 📦 [ZoneAttachmentHandler](io-microsphere-multiple-active-zone-ZoneAttachmentHandler) - Class - Since 1.0.0
- 🔌 [ZoneConstants](io-microsphere-multiple-active-zone-ZoneConstants) - Interface - Since 1.0.0
- 📦 [ZoneContext](io-microsphere-multiple-active-zone-ZoneContext) - Class - Since 1.0.0
- 📦 [ZonePreferenceFilter](io-microsphere-multiple-active-zone-ZonePreferenceFilter) - Class
- 🔌 [ZoneResolver](io-microsphere-multiple-active-zone-ZoneResolver) - Interface - Since 1.0.0

### microsphere-multiactive-netflix

**`io.microsphere.multiple.active.zone.netflix.eureka`**

- 📦 [EurekaInstanceInfoZoneResolver](io-microsphere-multiple-active-zone-netflix-eureka-EurekaInstanceInfoZoneResolver) - Class - Since 1.0.0
- 📦 [ZoneAttachmentPreRegistrationHandler](io-microsphere-multiple-active-zone-netflix-eureka-ZoneAttachmentPreRegistrationHandler) - Class - Since 1.0.0

**`io.microsphere.multiple.active.zone.netflix.ribbon`**

- 📦 [RibbonServerZoneResolver](io-microsphere-multiple-active-zone-netflix-ribbon-RibbonServerZoneResolver) - Class - Since ZoneResolver
- 📦 [ZonePreferenceServerListFilter](io-microsphere-multiple-active-zone-netflix-ribbon-ZonePreferenceServerListFilter) - Class - Since 1.0.0

**`io.microsphere.multiple.active.zone.netflix.spring.cloud.ribbon`**

- 📦 [DiscoveryClientServer](io-microsphere-multiple-active-zone-netflix-spring-cloud-ribbon-DiscoveryClientServer) - Class - Since ServiceInstance
- 📦 [DiscoveryClientServerList](io-microsphere-multiple-active-zone-netflix-spring-cloud-ribbon-DiscoveryClientServerList) - Class - Since DiscoveryClient

### microsphere-multiactive-spring

**`io.microsphere.multiple.active.zone.spring`**

- 📦 [AbstractZoneLocator](io-microsphere-multiple-active-zone-spring-AbstractZoneLocator) - Class - Since 1.0.0
- 📦 [CompositeZoneLocator](io-microsphere-multiple-active-zone-spring-CompositeZoneLocator) - Class - Since 1.0.0
- 📦 [DefaultZoneLocator](io-microsphere-multiple-active-zone-spring-DefaultZoneLocator) - Class - Since 1.0.0
- 🔌 [ZoneLocator](io-microsphere-multiple-active-zone-spring-ZoneLocator) - Interface - Since 1.0.0
- 📦 [ZoneUtils](io-microsphere-multiple-active-zone-spring-ZoneUtils) - Class - Since 1.0.0

**`io.microsphere.multiple.active.zone.spring.event`**

- 📦 [ZoneContextChangedEvent](io-microsphere-multiple-active-zone-spring-event-ZoneContextChangedEvent) - Class - Since 1.0.0
- 📦 [ZoneContextChangedListener](io-microsphere-multiple-active-zone-spring-event-ZoneContextChangedListener) - Class - Since 1.0.0

### microsphere-multiactive-spring-boot

**`io.microsphere.multiple.active.zone.spring.boot.autoconfigure`**

- 📦 [ZoneAutoConfiguration](io-microsphere-multiple-active-zone-spring-boot-autoconfigure-ZoneAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.multiple.active.zone.spring.boot.condition`**

- 🏷️ [ConditionalOnAvailabilityZoneAvailable](io-microsphere-multiple-active-zone-spring-boot-condition-ConditionalOnAvailabilityZoneAvailable) - Annotation - Since 1.0.0
- 🏷️ [ConditionalOnAvailabilityZoneEnabled](io-microsphere-multiple-active-zone-spring-boot-condition-ConditionalOnAvailabilityZoneEnabled) - Annotation - Since 1.0.0

### microsphere-multiactive-spring-cloud

**`io.microsphere.multiple.active.zone.spring.cloud`**

- 📦 [CloudServerZoneResolver](io-microsphere-multiple-active-zone-spring-cloud-CloudServerZoneResolver) - Class - Since 1.0.0

**`io.microsphere.multiple.active.zone.spring.cloud.autoconfigure`**

- 📦 [ZoneCloudAutoConfiguration](io-microsphere-multiple-active-zone-spring-cloud-autoconfigure-ZoneCloudAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.multiple.active.zone.spring.cloud.event`**

- 📦 [ZoneAttachmentListener](io-microsphere-multiple-active-zone-spring-cloud-event-ZoneAttachmentListener) - Class - Since 1.0.0

**`io.microsphere.multiple.active.zone.spring.cloud.loadbalancer`**

- 📦 [CustomizedLoadBalancerAutoConfiguration](io-microsphere-multiple-active-zone-spring-cloud-loadbalancer-CustomizedLoadBalancerAutoConfiguration) - Class - Since 1.0.0
- 📦 [CustomizedLoadBalancerClientConfiguration](io-microsphere-multiple-active-zone-spring-cloud-loadbalancer-CustomizedLoadBalancerClientConfiguration) - Class - Since 1.0.0
- 📦 [ZonePreferenceServiceInstanceListSupplier](io-microsphere-multiple-active-zone-spring-cloud-loadbalancer-ZonePreferenceServiceInstanceListSupplier) - Class - Since org.springframework.cloud.loadbalancer.core.ZonePreferenceServiceInstanceListSupplier

## Quick Links

- [Getting Started](https://github.com/microsphere-projects/microsphere-multiactive#getting-started)
- [Building from Source](https://github.com/microsphere-projects/microsphere-multiactive#building-from-source)
- [Contributing](https://github.com/microsphere-projects/microsphere-multiactive#contributing)
- [JavaDoc](https://javadoc.io/doc/io.github.microsphere-projects)

---

*This wiki is auto-generated from the source code of [microsphere-multiactive](https://github.com/microsphere-projects/microsphere-multiactive). To update, trigger the `wiki-publish` workflow.*
