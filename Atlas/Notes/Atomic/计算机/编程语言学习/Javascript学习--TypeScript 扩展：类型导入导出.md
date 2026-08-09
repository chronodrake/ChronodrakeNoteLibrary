---
topic: "TypeScript 扩展：类型导入导出"
source: "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
source_path: "计算机/编程语言学习/Javascript学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]"
---
# TypeScript 扩展：类型导入导出

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Javascript学习]]

TS 在 ESM 基础上，增加了专门的类型导入语法，用于导入接口、类型别名等纯类型内容：
```typescript
// 导出类型
export interface User {
  id: number;
  username: string;
}
export type UserRole = 'admin' | 'user';

// 专门导入类型，编译后会被完全移除，不产生运行时代码
import type { User, UserRole } from './types';
```
- **设计目的**：清晰区分「值导入」和「类型导入」，减少打包体积，规避部分编译边界问题。
- TS 也支持普通 import 导入类型，但 `import type` 是更规范的写法，也是生产级项目的标准实践。
