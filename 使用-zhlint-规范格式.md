[zhlint](https://github.com/Jinjiang/zhlint) 是一个用于中文的格式风格检查工具，通过使用 zhlint，可以跟据配置自动修正 Markdown 格式的文件，满足格式规范化的需求。

下面的教程是以 macOS 系统为基准，所有命令保证在 macOS 可用，大部分命令在 Windows 也基本可用，但可能会出现一些细节差异。

## 安装 zhlint

打开终端（Windows 打开命令提示符）

通过 `npm` 或 `yarn` 安装

```
# install through npm
npm install zhlint -g

# or through yarn
yarn global add zhlint

# or through pnpm
pnpm add zhlint -g
```

如果提示没有 `npm` 或者 `yarn`，可以先安装 [Node.js](https://nodejs.org/en/download)。

zhlint 安装完后可以执行 `zhlint --help` 查看是否安装成功。

## 配置 zhlint

新建一个用于存放文稿的文件夹，使用命令行进入该目录：

```
cd <filepath> 
```

使用命令行在该目录内创建一个名为 `.zhlintrc.json` 的文件：

```
touch .zhlintrc.json
```

Windows 可以使用

```
type nul > .zhlintrc.json
```

创建后可能无法直接在文件夹中找到这个文件，是因为这个文件是隐藏文件，macOS 可以使用快捷键 `⌘command + ⇧Shift + .` 显示隐藏文件，Windows 可以直接在资源管理器选择「视图」>「显示」>「隐藏」。

打开创建的 `.zhlintrc.json` 文件（如果没有 VS Code 这样的文本编辑器，可以用系统自带的「文本编辑」或者「记事本」打开），复制粘贴以下配置：

```
{
  "preset": "default",
  "rules": {
    "unifiedPunctuation": "traditional",
    "spaceOutsideHalfQuote": false,
    "halfWidthPunctuation": "（）",
    "skipZhUnits": " "
  }
}
```

完成后按 `⌘command (Ctrl) + S` 保存文件。

## 处理 Markdown 文件

把需要处理的 `.md` 文件移动到创建的文件夹，在命令行输入：

```
zhlint <文件名> --config .zhlintrc.json
```

上面的命令用于显示目标文档的格式问题，不会对内容进行任何改动。

```
zhlint <文件名> --fix --config .zhlintrc.json
```

上面的命令用于自动修复目标文档的格式问题，会直接对目标文档进行修改。

```
zhlint <文件名> --output <输出文件名> --config .zhlintrc.json
```

上面的命令用于自动修复目标文档的格式问题，会根据你输入的输出文件名创建一个已经修复好格式问题的新文件。