# electron-packaging-debrand

Electron 桌面应用打包与去品牌的通用技能（Skill）。固化自建 Electron 项目（主线）和逆向换壳第三方应用（换壳线）的实战经验，适用于 electron-builder 和 NSIS+asar 两条路径。

## 适用场景

- 使用 `electron-builder` 打包自建 Electron 桌面应用
- 使用 `asar` + NSIS 对现成应用进行去品牌改包
- 处理 rcedit、asar 字符串替换、i18n 文案、登录界面四层去品牌
- 出包前验证与跨平台打包说明

## 技能目录

| 章节 | 内容 |
|------|------|
| 一、先判断走哪条线 | 主线（自建） vs 逆向换壳线，避免找错路径 |
| 二、红线 | rcedit 使用、asar 替换规则、数据隔离与认证 |
| 三、主线打包流程 | electron-builder 构建 + NSIS 打包，含镜像加速 |
| 四、逆向换壳打包流程 | asar 解包 → 替换 → 重打包 |
| 五、登录界面去品牌四层 | 图片 Logo、i18n 文案、provider displayName、协议 scheme |
| 六、出包验证清单 | tsc、测试、实渲染、安装/卸载/升级三阶段 |
| 七、批量删目录 | Windows safe-delete-shim 绕过方式 |
| 八、常见坑与对策 | SSL、insteadOf 代理重写、safe-delete-shim 等 |
| 九、跨平台打包说明 | Windows/macOS/Linux 构建环境限制 |

## 快速开始

```bash
# 1. 进入你的 Electron 项目目录
cd /path/to/your/project

# 2. 修改版本（可选）
node -e "const f=require('fs');const p=JSON.parse(f.readFileSync('package.json'));p.version='0.x.y';f.writeFileSync('package.json',JSON.stringify(p,null,2)+'\n')"

# 3. 构建前端
npm run build

# 4. 打包 Windows NSIS（建议指定新输出目录，避免 safe-delete-shim 拦截）
ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/ npx electron-builder --win nsis --config.directories.output=release-new
```

更多详细内容请参阅 [`SKILL.md`](./SKILL.md)。

## 贡献

欢迎提 Issue 或 Pull Request 补充更多打包/去品牌经验。

## 许可证

MIT
