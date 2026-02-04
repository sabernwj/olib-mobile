# AGENTS.md - Olib Mobile 项目开发规范

## 构建/分析/测试命令

```bash
# 安装依赖
flutter pub get

# 运行应用
flutter run

# 在特定平台运行
flutter run -d android
flutter run -d ios

# 代码分析
flutter analyze

# 运行测试
flutter test

# 运行单个测试文件
flutter test test/unit_test.dart

# 按名称运行单个测试
flutter test --name "test name"

# 构建 APK
flutter build apk --release

# 构建特定平台
flutter build ios
flutter build web
flutter build windows
flutter build macos
flutter build linux

# 代码生成 (Freezed, Riverpod, Hive)
flutter pub run build_runner build

# 监听模式代码生成
flutter pub run build_runner watch

# 清理生成的文件
flutter pub run build_runner clean

# 代码格式化
dart format .
dart format lib/

# 检查依赖
flutter pub outdated
flutter pub upgrade
```

## 代码风格规范

### 导入规范
- 外部依赖使用 `package:` 导入
- 项目文件使用相对路径导入: `import '../models/book.dart';`
- 分组导入: SDK → Flutter → 第三方库 → 项目文件
- 每组内按字母顺序排序
- 导入顺序: Flutter SDK → Flutter 包 → 第三方包 → 项目文件

### 格式规范
- 使用 2 空格缩进
- 最大行长度: 80 字符
- 多行参数使用尾随逗号
- 字符串优先使用单引号
- 尽可能使用 `const` 修饰 widget

### 命名规范
- **类名**: PascalCase (例如: `BookCard`, `HomeScreen`)
- **文件名**: snake_case (例如: `home_screen.dart`, `book_card.dart`)
- **变量/函数**: camelCase (例如: `isLoading`, `getBooks()`)
- **常量**: 局部使用 camelCase，枚举类型使用 PascalCase (例如: `primaryColor`)
- **私有成员**: 以下划线前缀 (例如: `_buildMetaRow()`)
- **Provider**: 使用 `lowerCamelCaseProvider` 后缀 (例如: `booksProvider`)

### 类型与模型
- 使用 Freezed 创建不可变数据模型并支持 JSON 序列化
- 生成代码文件: `*.freezed.dart` 和 `*.g.dart`
- 使用 `@JsonKey()` 进行 JSON 字段映射
- 可选字段使用可空类型: `String? title`
- 参数类实现 equality 和 hashCode

### 状态管理 (Riverpod)
- 使用 `FutureProvider` 进行异步数据获取
- 使用 `StateNotifier` 处理复杂状态和行为
- 使用 `StateNotifierProvider` 暴露 notifier
- 使用 `.family` 创建带参数的 provider
- 使用 `ref.watch()` (在 build 中) 或 `ref.read()` (在回调中) 访问 provider

### Widget 结构
- 简单无状态 widget 使用 `ConsumerWidget`
- 有状态 widget 使用 `ConsumerStatefulWidget` + `ConsumerState`
- 尽可能使用 `const` 构造函数
- 将复杂 widget 提取为私有方法: `_buildBookGrid()`
- 私有 widget 类以下划线前缀命名 (例如: `_HomeTab`)

### 错误处理
- API 调用使用 try-catch 包裹
- 使用 `AsyncValue` 处理 loading/error/data 状态
- UI 中使用 `.when()` 或 `.whenOrNull()` 处理错误
- 记录错误但在 UI 中优雅处理
- 异步回调中 setState 前检查 `mounted`

### 导航
- 使用 `routes/app_routes.dart` 中定义的命名路由
- 通过 `ModalRoute.of(context)!.settings.arguments` 传递参数
- 使用 `Navigator.of(context).pushNamed(AppRoutes.home)` 导航

### 本地化
- 使用 `AppLocalizations.of(context).get('key')` 获取翻译
- 新字符串添加到 `l10n/app_localizations.dart`
- 支持 16+ 种语言

### 存储
- 使用 Hive 进行本地存储
- 通过 `HiveService` 单例访问
- 复杂数据使用类型安全 box

### 主题与颜色
- 使用 `theme/app_colors.dart` 中的颜色 (例如: `AppColors.primary`)
- 通过 `Theme.of(context)` 访问主题
- 在 `theme/app_theme.dart` 中定义主题

### 服务与 API
- 为 API 调用创建服务类
- 使用 `http` 或 `dio` 包进行网络请求
- 在服务层处理响应解析，向 UI 返回模型
- 使用 `AuthStorage` 存储凭证，使用 `HiveService`

### 注释
- 公共 API 使用 `///` 编写文档注释
- 内联注释使用 `//` 解释"为什么"，而非"是什么"
- 保持注释简洁有意义
- 允许使用中文注释说明特定上下文

### 项目结构
```
lib/
├── constants/      # 常量和配置
├── l10n/           # 本地化文件
├── models/         # 数据模型 (Freezed)
├── providers/      # Riverpod 状态管理
├── routes/         # 路由定义
├── screens/        # UI 页面 (按功能分子目录)
├── services/       # API 和存储服务
├── theme/          # 主题配置
├── utils/          # 工具函数
├── widgets/        # 可复用 UI 组件
└── main.dart       # 应用入口
```

### 依赖包
核心包:
- **状态管理**: `flutter_riverpod`, `riverpod_annotation`
- **HTTP**: `dio`, `http`
- **存储**: `hive`, `shared_preferences`
- **UI**: `google_fonts`, `cached_network_image`, `flutter_slidable`
- **代码生成**: `freezed`, `json_serializable`, `build_runner`
- **工具**: `url_launcher`, `share_plus`, `path_provider`

### 代码生成
修改后记得重新生成代码:
- Freezed 模型: `flutter pub run build_runner build`
- 添加 `part 'filename.freezed.dart';` 和 `part 'filename.g.dart';`

### 测试 (实现时)
- 在 `test/` 目录创建测试文件
- 使用 `flutter_test` 包
- 使用 `mockito` 或手动 mock 依赖
- 遵循 AAA 模式: Arrange → Act → Assert
