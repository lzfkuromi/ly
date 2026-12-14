# 上传「肩部与身体特效显示数据.json」到 GitHub

这个文件夹是给你自己上传用的，**不需要安装 git**，只用 Windows 自带的 PowerShell 调 GitHub 接口。

## 文件清单

| 文件 | 作用 |
| --- | --- |
| `肩部与身体特效显示数据.json` | 要上传的数据（和桌面那份一样） |
| `上传到GitHub.ps1` | 主脚本：文件已存在就更新，不存在就新建，可重复运行 |
| `双击运行上传.bat` | 双击就能跑，按提示输入仓库名和 Token |
| `README.md` | 本说明 |

## 一、先准备 Token（只需一次）

1. 打开 https://github.com/settings/tokens
2. 右上角 `Generate new token` → 选 `Generate new token (classic)`
3. Note 随便写（如 `yl-upload`），Expiration 选 30 天或更久
4. 勾选权限：**`repo`**（要传到私有仓库必须勾；公共仓库勾 `public_repo` 也行）
5. 点最下面 `Generate token`，把 `ghp_xxxxxxxx` 复制下来

> Token 只显示一次，丢了就重新生成。不要把它写进任何文件、不要发给别人。脚本只在内存里用，不落盘。

## 二、上传

双击 `双击运行上传.bat`，按提示输入：

```
请输入仓库全名（owner/repo，例如 zhangsan/yl-efx-data）：你的用户名/仓库名
请输入 GitHub Token（输入时不显示）：粘贴刚才的 ghp_ 开头的串
```

看到 `[成功] 上传完成` 就完事了，会打印提交号和网页地址。

默认传到仓库里的 `data/肩部与身体特效显示数据.json`。

## 三、命令行用法（可选）

在 PowerShell 里执行（注意先 `cd` 到本文件夹）：

```powershell
# 最简单：交互输入 Token
.\上传到GitHub.ps1 -Repo zhangsan/yl-efx-data

# 指定分支和仓库内路径
.\上传到GitHub.ps1 -Repo zhangsan/yl-efx-data -Branch main -PathInRepo docs/肩部特效.json

# 用环境变量传 Token（不写进命令行历史）
$env:GITHUB_TOKEN = 'ghp_xxx'
.\上传到GitHub.ps1 -Repo zhangsan/yl-efx-data
```

参数说明：

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `-Repo` | 空（会提示输入） | `owner/repo` |
| `-Token` | 环境变量 `GITHUB_TOKEN` | 不传则交互输入，不回显 |
| `-FilePath` | 本目录的 JSON | 要传的本地文件 |
| `-PathInRepo` | `data/肩部与身体特效显示数据.json` | 仓库里的位置 |
| `-Branch` | 仓库默认分支 | 一般不用填 |
| `-Message` | `chore: 添加肩部与身体特效显示数据` | 提交说明 |

## 四、常见错误

| 现象 | 原因 / 处理 |
| --- | --- |
| `[失败] Token 无效或已过期（401）` | Token 抄错或已失效，重新生成 |
| `[失败] 访问不到仓库（404）` | 仓库名写错，或 Token 没有这个仓库的 `repo` 权限 |
| `[失败] 目标路径是一个目录` | `-PathInRepo` 只写了目录，要带文件名 |
| `409 冲突` | 空仓库刚建时偶发，指定 `-Branch main` 再跑一次 |
| 中文文件名变成 `%E8%82%A9...` | 正常现象，脚本已做 URL 编码，网页上显示的还是中文 |
| 双击闪退 | 用右键 `使用 PowerShell 运行`，或在 PowerShell 里手动执行脚本看报错 |

## 五、如果你想用 git 命令行（另一条路）

本机目前没装 git。真要装，装完在文件夹里执行：

```bat
git init
git remote add origin https://github.com/你的用户名/你的仓库.git
git add .
git commit -m "add 肩部与身体特效显示数据.json"
git branch -M main
git push -u origin main
```

推送时会让你输入用户名和密码，**密码处要填 Token**（GitHub 已不支持账号密码推送）。
这条路更适合以后持续维护；只传一两个文件的话，用上面的脚本更省事。
