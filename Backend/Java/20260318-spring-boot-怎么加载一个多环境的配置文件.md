---
aliases:
  - "Spring Boot 加載多環境配置文件"
group: "Java"
subGroup: "Spring Boot"
scope: "概念題"
tags: ["Spring Boot", "配置管理", "Profiles"]
level: "Mid"
status: "未驗證"
date: 2026-03-18
---

# 問題

> Spring Boot 怎麼加載一個多環境的配置文件？

# 出題意圖

考察對 Spring Boot 核心配置機制的理解，特別是 **Profile** 機制的應用。這對於保證應用在開發（dev）、測試（test）、生產（prod）環境中具備不同的行為至關重要。

# 答案

Spring Boot 主要通過 **Profile (配置文件)** 機制來實現多環境配置的加載與切換。

### 1. 命名約定方式
Spring Boot 會自動掃描格式為 `application-{profile}.properties` 或 `application-{profile}.yml` 的文件。
- 例如：`application-dev.yml`、`application-prod.yml`。
- **加載邏輯**：主配置文件 `application.yml` 始終會被加載，環境特定的配置會覆蓋主配置中的同名屬性。

### 2. YAML 多文檔塊方式 (單文件)
在同一個 YAML 文件中使用 `---` 分隔符，並結合 `spring.config.activate.on-profile` 屬性。
```yaml
spring:
  profiles:
    active: dev
---
spring:
  config:
    activate:
      on-profile: dev
server:
  port: 8081
---
spring:
  config:
    activate:
      on-profile: prod
server:
  port: 80
```

### 3. 激活 Profile 的方式
- **配置文件**：在 `application.yml` 中設置 `spring.profiles.active=dev`。
- **命令行參數**：啟動時指定 `java -jar app.jar --spring.profiles.active=prod`。
- **環境變量**：設置 OS 環境變量 `SPRING_PROFILES_ACTIVE=prod`。
- **JVM 參數**：`-Dspring.profiles.active=prod`。

# 思路

## 核心問題

如何在不修改代碼的前提下，讓應用根據部署環境自動切換數據庫連接、端口號、緩存策略等配置？

## 核心思路

- **分而治之**：將通用配置與環境配置解耦。
- **優先級覆蓋**：Spring Boot 擁有一套嚴格的配置優先級順序（命令行參數 > 環境變量 > Profile 特定配置 > 通用配置）。

## 完整思路

1. **定義 Profile**：創建多個特定環境的配置文件。
2. **外部化激發**：在 CI/CD 流程中，通過命令行參數或環境變量動態注入當前環境標識。
3. **組件條件加載**：配合 `@Profile` 註解，甚至可以控制某些 Bean 僅在特定環境下才被加載到容器中（如 Mock 服務僅在 dev 下啟動）。

# 衍生問題

1. [[20251121-spring-boot自动配置原理|Spring Boot 自动配置原理]]
2. **加載順序**：如果同一個屬性在 `application.properties` 和環境變量中都存在，誰的優先級更高？
3. **配置中心**：在微服務大規模部署時，依然手寫多個文件有什麼缺點？（推薦引入 Nacos 或 Apollo 等分佈式配置中心）。
4. **敏感信息**：生產環境的數據庫密碼不適合寫在代碼庫的 YAML 裡，該如何處理？（使用環境變量注入或配置中心加密）。
