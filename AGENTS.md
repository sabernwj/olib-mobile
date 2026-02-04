# Repository Guidelines

## 项目结构与模块组织
- `lib/`：Flutter 业务代码。重点目录：`models/`（Freezed 模型）、`providers/`（Riverpod）、`screens/`、`services/`、`widgets/`、`routes/`、`theme/`、`l10n/`、`utils/`、`main.dart`。
- 平台目录：`android/`、`ios/`、`web/`、`linux/`、`macos/`、`windows/`。
- `assets/`：图片、字体与其他资源。
- 测试放在 `test/`（需要时新增）。

## 构建、测试与开发命令
- `flutter pub get`：安装依赖。
- `flutter run`（或 `flutter run -d android|ios`）：本地运行。
- `flutter analyze`：静态分析。
- `flutter test` 或 `flutter test test/unit_test.dart`：运行测试。
- `flutter build apk --release`（或 `flutter build ios|web|windows|macos|linux`）：发布构建。
- 代码生成：`flutter pub run build_runner build`（或 `watch` / `clean`）。

## 代码风格与命名规范
- 2 空格缩进，行宽 80，优先单引号。
- 组件尽量 `const`，多行参数使用尾随逗号。
- 导入顺序：SDK → Flutter → 第三方 → 项目（相对路径），分组内按字母排序。
- 命名：类 `PascalCase`，文件 `snake_case`，变量/函数 `camelCase`，Provider `lowerCamelCaseProvider`。

## 测试指南
- 使用 `flutter_test`，测试放在 `test/`，命名清晰直观。
- 按 AAA（Arrange/Act/Assert）组织测试，必要时用 `mockito`。

## 提交与合并请求规范
- 提交记录以简短动词/描述为主，可中英文，尽量精炼。
- PR 需包含清晰描述、关联问题（如有），UI 变更请附截图。
- 说明新增依赖、迁移或需要运行的代码生成步骤。

## 本地化与数据模型
- 文案位于 `lib/l10n/`，通过 `AppLocalizations` 访问。
- 数据模型使用 Freezed，生成 `*.freezed.dart` 与 `*.g.dart`。
