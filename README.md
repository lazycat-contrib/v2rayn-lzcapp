# v2rayN WebAPI — LazyCat 打包

把 [dockers-x/v2rayn](https://github.com/dockers-x/v2rayn) 的无界面 v2rayN 服务端
打包成懒猫（LazyCat）LPK v2 应用，发布到喵喵商店。

## 组成

- **服务端**：`ghcr.io/dockers-x/v2rayn`，由上游 2dust/v2rayN 的
  `v2rayN-linux-*-WebAPI.zip` 发布包构建，内置 xray / sing-box / mihomo 内核。
- **控制面板**：上游镜像不附带网页界面（根路径按设计返回 404），
  因此把 [Nozilla-X/v2rayN-WebUI](https://github.com/Nozilla-X/v2rayN-WebUI)
  v1.1.0 的构建产物放在 `content/web/`，由 LPK 的 content 目录直接提供。
  该面板默认同源访问 API，无需额外配置 CORS。

## 路由

| 路径 | 后端 |
| --- | --- |
| `/api` | `http://v2rayn:5080/api/` |
| `/` | `file:///lzcapp/pkg/content/web/` |

代理端口 10808 不对外发布：该端口没有身份验证，暴露即成为开放代理。

## 镜像交付

`ghcr.1ms.run` 与 `docker.1ms.run` 对该镜像返回 `NAME_UNKNOWN`（加速器按内容策略拦截），
无法使用 mirror 模式，因此 `.github/lazycat-action.yml` 使用 `delivery.mode: lazycat`，
由 Action 把镜像复制进懒猫镜像仓库后再打包发布。

## 构建

```sh
lzc-cli project release -o v2rayn.lpk
```

发布由 `.github/workflows/lazycat.yml` 调用 `ca-x/lazycat-github-action@v1` 完成，
仅发布到喵喵商店（官方商店关闭）。

## 许可

上游 v2rayN 为 GPL-3.0，见 `LICENSE`。`content/web/` 下的面板文件来自
Nozilla-X/v2rayN-WebUI，同样为 GPL-3.0。
