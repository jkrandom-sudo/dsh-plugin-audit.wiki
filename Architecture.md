# 架构与开发

## 目录结构

```
src/
├── scanner/            # 与 harness 无关的纯引擎：walk → detect → manifest
│   ├── walk.ts         #   只读文件收集（上限/跳目录/不可读计数）
│   ├── detect.ts       #   绑定名感知能力检测
│   ├── manifest.ts     #   package.json 与 cordis.patch.yml 分析
│   ├── patterns.ts     #   共享安全正则（CREDENTIAL_PATH / SENSITIVE_ENV）
│   └── types.ts        #   Finding / PermissionProfile / AuditReport
├── report.ts           # Markdown 权限卡渲染（含表格注入转义）
├── runtime.ts          # 适配 Cordis/DSH 工具契约（参数窄化、format 分支）
├── sentinel/           # 哨兵：rules.ts 纯决策规则 + index.ts waterfall 监听器
├── events.ts           # 宿主工具管线 waterfall 的 cordis Events 类型声明
├── invariant.ts        # 只读契约的 invariant 伴随插件
└── index.ts            # 插件入口（注册工具、武装哨兵）
tests/
├── fixtures/           # 样本插件：suspicious / clean / patch-override
├── harness.ts          # 以宿主真实 exec 形状派发的测试 harness
└── *.spec.ts           # 89 个测试（scanner/sentinel/生命周期/invariant/报告渲染）
```

设计要点：

- **scanner 与 sentinel/rules 是纯函数模块**，不依赖 Cordis，可脱离宿主单测；
- **`src/events.ts` 把宿主的 `tools/pre-execute` / `tools/post-execute` waterfall 声明到 cordis `Events` 接口上**——监听器形状编译期受检。这是 v0.1.2 引入的机制：v0.1.x 的哨兵读错了 exec 字段名（`args` vs 宿主真实的 `arguments`），全程绿灯却生产空转；类型增强让同类错误在 `tsc` 阶段直接爆炸；
- **包同时发布 TypeScript 源码与 `./src/*` export**，遵循官方 [dsh-external/plugin-template](https://github.com/dsh-external/plugin-template) 约定——DSH 开发工具可从源码直接加载 link 安装的插件（如 HMR 场景）。

## 本地开发

```bash
pnpm install
pnpm typecheck   # 两个 tsconfig（构建 + vitest）
pnpm test        # vitest：8 个测试文件，89 个用例
pnpm build       # tsc -b && tsdown -> lib/
```

## 验证策略

1. **单测全绿**是底线；harness 以宿主真实 exec 形状 `{ name, arguments }` 派发 waterfall；
2. **触碰 Cordis 接线的改动**（哨兵、invariant、工具注册）还需真实环境验证：进程内用 `dsh-app-boot` 的 `boot()` 启动本机真实 `web` profile 组合（bundle patches + profile patches + home patches，webserver overlay 到端口 0），boot 返回 root ctx 后直接断言——`ctx.get('tools').get('plugin_audit')` 查注册、`ctx.waterfall('tools/pre-execute', exec, inner)` 验哨兵。loader 是 fail-fast 的，任何条目 pending 都会中止 boot，零错误启动即加载证据。

> 教训记录：当测试替身和生产事实由同一个假设驱动时，绿灯什么也证明不了。验证要对着宿主的真实源码形状来。

## 发布流程

feature 分支 → 本地验证 → PR（描述附验证结论）→ 合并 → 语义化版本 bump → `npm publish` → 打 `vX.Y.Z` tag → `gh release create`（分类 notes + 验证结论 + Full Changelog，标 Latest）。

## 贡献

- Bug 与漏报：[Issues](https://github.com/jkrandom-sudo/dsh-plugin-audit/issues)
- 改动请遵循上面的验证与发布流程；`pnpm typecheck && pnpm test && pnpm build` 必须全绿
