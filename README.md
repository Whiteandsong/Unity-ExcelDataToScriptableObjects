# Unity Excel Data Importer

> A Unity editor tool that automatically converts Excel (.xlsx) data into native Unity ScriptableObject assets.  
> Features automatic C# class generation, no coding required, customizable paths, and automated compilation workflow.

**Compatible Versions**: Unity 2019.4 LTS and above

## Package Contents

```
ExcelDataImporter/
├── Editor/
│   ├── ExcelImportWindow.cs     # Main tool window
│   └── ImportConfigSO.cs         # Configuration data class
└── Plugins/
    └── EPPlus.dll                # Excel parsing library (v4.x)
```

## Key Features

* **One-Click Generation**: Automatically generates C# classes (.cs) and ScriptableObject assets (.asset) based on Excel headers.
* **Zero Runtime Dependencies**: Generated scripts are pure data classes with no runtime overhead.
* **Auto-Save Configurations**: Data configurations are automatically saved to the specified path and loaded on next launch.
* **Smart Path Management**:
    * Support for setting **global default** generation paths.
    * Support for **individual path overrides** for each configuration (drag-and-drop folders).
    * Smart fallback: Uses default paths when individual paths are not specified.
* **Rich Type Support**: Supports Unity's built-in types like `int`, `float`, `string`, `bool`, `double`, `enum`, etc.
* **Advanced Types**:
    * `List<type>`: Automatically parses comma-separated lists.
    * `path<Type>`: Fills in Resources path to automatically load `GameObject`, `Sprite`, and other references.

## Dependencies

This tool requires the **EPPlus** library to parse Excel files.  
Ensure your project includes `EPPlus.dll` version 4.x (included in package).

## Usage

1. Open Unity and click **Tools** → **Excel Data Import Window** in the menu bar.
2. In **Global Default Settings**, configure Excel storage location, SO output path, and script output path.
3. Click **"Add New Configuration"**.
4. Fill in configuration details:
    * **(Optional) Class Name**: Generated C# class name (e.g., `EnemyData`).
    * **Excel File Name**: File name without .xlsx extension (e.g., `GameConfig`).
    * **Sheet Index**: Worksheet number (starting from **0**).
    * **(Optional) SO Path/Script Path**: Drag in folders to specify custom generation locations; leave empty to use defaults.
5. Click **"One-Click Import (Generate Script and Assets)"**.
    * Wait for Unity compilation to complete; the tool will automatically continue and generate assets.
6. To update data only, click **"Import Data (Update Only)"**.
7. For batch updates, click **"⚡ Batch Update All Data"** at the bottom.

## Excel Format Specification

Excel tables must follow a fixed **3-row header structure**:

| Row | Purpose | Description |
|:---:|:---|:---|
| **Row 1** | Field Names | C# class field names (e.g., `id`, `name`) |
| **Row 2** | Field Types | Data types (e.g., `int`, `string`) |
| **Row 3+** | Data Content | Actual data, one record per row |

### Example

| #Comment | id | name | health | dropItems | prefabPath |
|:---|:---|:---|:---|:---|:---|
| **Ignored** | **int** | **string** | **float** | **List\<string>** | **path\<GameObject>** |
| Comment here | 1001 | Goblin | 50.5 | Coin,Potion | Enemies/Goblin |
| Comment here | 1002 | Orc | 120 | Sword,Shield,Coin | Enemies/Orc |
| Comment here | 1003 | Dragon | 500 | Gem | Enemies/Dragon |

## Supported Type Formats

* **Basic Types**: `int`, `float`, `bool` (TRUE/FALSE), `string`, `double`.
* **Enums**: Directly fill in the Enum's string name (must create corresponding Type in Unity first).
    * *Excel format:*
    ```
    | enemyType |
    | EnemyType |
    | Normal    |  ← Corresponds to EnemyType.Normal
    | Elite     |  ← Corresponds to EnemyType.Elite
    | Boss      |  ← Corresponds to EnemyType.Boss
    ```
* **Lists**: `List<string>`, `List<int>`, etc.
    * *Excel format*: `ItemA,ItemB,ItemC` (separated by English commas).
* **Resource Paths**: `path<Type>`
    * *Excel format*: Fill in relative path under `Resources` folder (e.g., `Icons/Skill01`), no extension needed.
    * *Generated result*: Automatically calls `Resources.Load<Type>` and displays reference in Inspector.


# Unity Excel Data Importer
> 一个Unity编辑器工具，用于将Excel (.xlsx) 数据自动转换为 Unity 原生的 ScriptableObject 资产。
> 支持自动生成 C# 数据类、无需编写代码、支持路径自定义、自动编译后续处理。

**适用版本**: Unity 2019.4 LTS 及以上

## 包含内容

```
ExcelDataImporter/
├── Editor/
│   ├── ExcelImportWindow.cs     # 主窗口工具
│   └── ImportConfigSO.cs         # 配置数据类
└── Plugins/
    └── EPPlus.dll                # Excel 解析库 (v4.x)
```

## 主要特性

* **一键生成**：自动根据 Excel 表头生成 C# 类 (.cs) 和 ScriptableObject (.asset)。
* **无需 Runtime 代码**：生成的脚本是纯粹的数据类，运行时零依赖。
* **自动存档**： 添加的数据配置会自动存档到指定路径，并在每次打开时读取。
* **智能路径管理**：
    * 支持设置**全局默认**生成路径。
    * 支持为每个配置**单独指定**生成文件夹（支持拖拽文件夹）。
    * 支持智能回退：如果不指定单独路径，自动使用默认路径。
* **类型丰富**：支持Unity自带的 `int`, `float`, `string`, `bool`, `double`, `enum`等常用类型。
* **高级类型**：
    * `List<type>`: 自动解析逗号分隔的列表。
    * `path<Type>`: 填写 Resources 路径，自动加载为 `GameObject`, `Sprite` 等引用。

## 依赖 (Dependencies)
本工具依赖于 **EPPlus** 库来解析 Excel。
确保你的项目中包含 `EPPlus.dll` 且为EPPLus 4.x版本(package中已包含)

## 使用方法
1.  打开 Unity，点击菜单栏 **Tools** -> **Excel Data Import Window**。
2.  在 **全局默认设置** 中，设置 Excel 存放位置、生成的 SO 路径和脚本路径。
3.  点击 **"添加新配置"**。
4.  填写配置信息：
    * **（可选）类名**：生成的 C# 类名（如 `EnemyData`）。
    * **Excel文件名**：文件名（不带 .xlsx 后缀，如 `GameConfig`）。
    * **Sheet索引**：第几个工作表（从 1 开始）。
    * **(可选) SO路径/脚本路径**：如果想把这个文件生成到非默认位置，拖入文件夹即可；否则留空。
5.  点击 **"一键生成"**。
    * 等待 Unity 编译完成后，工具会自动继续运行并生成资源。
6.  如果仅仅需要更新数据，点击 **"仅更新数据"**。
7.  如果需要批量更新，点击底部的 **"批量更新"**。

## Excel 格式规范
Excel 表格必须遵循固定的 **3 行表头结构**：
| 行号 | 用途 | 说明 |
|:---:|:---|:---|
| **第 1 行** | 字段名 | C# 类的字段名（如 `id`, `name`） |
| **第 2 行** | 字段类型 | 数据类型（如 `int`, `string`） |
| **第 3 行起** | 数据内容 | 实际数据，每行一条记录 |

### 示例

| #注释 | id | name | health | dropItems | prefabPath |
|:---|:---|:---|:---|:---|:---|
| **忽略** | **int** | **string** | **float** | **List\<string>** | **path\<GameObject>** |
| 这是注释 | 1001 | Goblin | 50.5 | Coin,Potion | Enemies/Goblin |
| 这是注释 | 1002 | Orc | 120 | Sword,Shield,Coin | Enemies/Orc |
| 这是注释 | 1003 | Dragon | 500 | Gem | Enemies/Dragon |

## 支持的类型格式

* **基本类型**: `int`, `float`, `bool` (TRUE/FALSE), `string`, `double`.
* **枚举**: 直接填写 Enum 的字符串名称（需要在Unity中创建对应的Type）。
    * *Excel填法： 
    ```
    | enemyType |
    | EnemyType |
    | Normal    |  ← 对应 EnemyType.Normal
    | Elite     |  ← 对应 EnemyType.Elite
    | Boss      |  ← 对应 EnemyType.Boss
    ```
* **列表**: `List<string>`, `List<int>` 等。
    * *Excel填法*: `ItemA,ItemB,ItemC` (使用英文逗号分隔)。
* **资源路径**: `path<Type>`
    * *Excel填法*: 填写 `Resources` 文件夹下的相对路径（如 `Icons/Skill01`），不需要提供extension。
    * *生成结果*: 自动调用 `Resources.Load<Type>` 并在 Inspector 中显示引用。
