# Flutter View Conventions（Flutter 视图约定）

## 四层级分类

```
原生或第三方控件 -> 业务无关控件 -> 业务控件 -> 页面
```

Allow upper levels to compose lower levels. Do not let a lower level import or depend on concepts from a higher level.

### Level 1: Native or third-party controls

Treat Flutter SDK and package Widgets as primitive rendering, layout, input, and platform capabilities.

### Level 2: Business-independent controls

Build reusable project controls from native or third-party controls. Keep APIs generic and independent of features.

### Level 3: Business controls

Represent a meaningful feature region. Compose lower-level controls and hide details.

### Level 4: Page

Use the page as the view composition root.

## 应用指南

For complex Flutter pages or components, classify controls into the four levels and ensure dependency direction is correct.
