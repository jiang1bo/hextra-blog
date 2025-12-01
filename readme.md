

## 基于hugo+hextra搭建一个文档展示页和博客

<img src="./static/1.png" style="zoom:80%;" />

**Hextra 是一个基于 [Tailwind CSS](https://tailwindcss.com/) 构建的现代化、高性能且开箱即用的 [Hugo](https://gohugo.io/) 主题。专为打造文档、博客和网站而设计，它提供丰富的内置功能和灵活配置，满足多样化需求。**

### 将Hextra设置为Git子模块 

#### 先决条件 

在开始之前，您需要安装以下软件：

- [Hugo（扩展版）](https://gohugo.io/installation/)
- [Git](https://git-scm.com/)

#### 步骤 

### 初始化一个新的Hugo站点 

```shell
hugo new site my-site --format=yaml
```

### 将Hextra主题添加为Git子模块 

切换到站点目录并初始化一个新的Git仓库：

```shell
cd my-site
git init
```

然后，将Hextra主题添加为Git子模块：

```shell
git submodule add https://github.com/imfing/hextra.git themes/hextra
```

配置`hugo.yaml`以使用Hextra主题，添加以下内容：

```yaml
theme: hextra
```

### 创建您的内容页面 

为主页和文档页面创建新内容：

```shell
hugo new content/_index.md
hugo new content/docs/_index.md
```

### 本地预览站点 

```shell
hugo server --buildDrafts --disableFastRender
```

您的新站点预览可在`http://localhost:1313/`查看。

当使用[CI/CD](https://en.wikipedia.org/wiki/CI/CD)部署Hugo网站时，确保在运行`hugo`命令之前执行以下命令至关重要。

```shell
git submodule update --init
```

如果不运行此命令，主题文件夹将不会被填充Hextra主题文件，导致构建失败。

<details class="hx:last-of-type:mb-0 hx:rounded-lg hx:bg-neutral-50 hx:dark:bg-neutral-800 hx:p-2 hx:mt-4 hx:group" open="" style="box-sizing: border-box; border: 0px solid; margin: 16px 0px 0px; padding: 8px; border-radius: 8px; background-color: oklch(0.985 0 0);"><div class="hx:p-2 hx:overflow-hidden" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 8px; overflow: hidden;"><p style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; --tw-leading: calc(.25rem*7); line-height: 28px;">要更新仓库中的所有子模块到最新提交，运行以下命令：</p><div class="hextra-code-block hx:relative hx:mt-6 hx:first:mt-0 hx:group/code" style="box-sizing: border-box; border: 0px solid; margin: 24px 0px 0px; padding: 0px; position: relative; --tw-leading: calc(.25rem*5); font-size: 0.9em; line-height: 20px;"><div style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><div class="highlight" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><pre tabindex="0" class="chroma" style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 16px; padding: 0px; font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-feature-settings: normal; font-variation-settings: normal; font-size: 0.9em; background-color: oklab(0.498133 -0.0388561 -0.17732 / 0.05); overflow-x: auto; --tw-font-weight: 500; font-weight: 500; -webkit-font-smoothing: auto; border-radius: 12px; padding-inline: 16px; padding-block: 16px;"><code class="language-shell" data-lang="shell" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-feature-settings: normal; font-variation-settings: normal; font-size: 1em;"><span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; display: flex;"><span class="cl" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;">git submodule update --remote</span></span></code></pre></div></div><div class="hextra-code-copy-btn-container hx:opacity-0 hx:transition hx:group-hover/code:opacity-100 hx:flex hx:gap-1 hx:absolute hx:m-[11px] hx:right-0 hx:top-0" style="box-sizing: border-box; border: 0px solid; margin: 11px; padding: 0px; position: absolute; top: 0px; right: 0px; display: flex; gap: 4px; opacity: 0; transition-property: color, background-color, border-color, outline-color, text-decoration-color, fill, stroke, --tw-gradient-from, --tw-gradient-via, --tw-gradient-to, opacity, box-shadow, transform, translate, scale, rotate, filter, -webkit-backdrop-filter, backdrop-filter, display, visibility, content-visibility, overlay, pointer-events; transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1); transition-duration: 0.15s;"><button class="hextra-code-copy-btn hx:group/copybtn hx:cursor-pointer hx:transition-all hx:active:opacity-50 hx:bg-primary-700/5 hx:border hx:border-black/5 hx:text-gray-600 hx:hover:text-gray-900 hx:rounded-md hx:p-1.5 hx:dark:bg-primary-300/10 hx:dark:border-white/10 hx:dark:text-gray-400 hx:dark:hover:text-gray-50" title="复制代码" style="box-sizing: border-box; border: 1px solid oklab(0 0 0 / 0.05); margin: 0px; padding: 6px; font: inherit; letter-spacing: inherit; color: oklch(0.446 0.03 256.802); opacity: 0.85; background-color: oklab(0.498133 -0.0388561 -0.17732 / 0.05); border-radius: 6px; appearance: button; cursor: pointer; transition-property: all; transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1); transition-duration: 0.15s; --tw-backdrop-blur: blur(12px); backdrop-filter: blur(12px);"><div class="hextra-copy-icon hx:group-[.copied]/copybtn:hidden hx:pointer-events-none hx:h-4 hx:w-4" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; pointer-events: none; height: 16px; width: 16px;"><svg fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"></path></svg></div></button></div></div><p style="box-sizing: border-box; border: 0px solid; margin: 24px 0px 0px; padding: 0px; --tw-leading: calc(.25rem*7); line-height: 28px;">要将Hextra更新到最新提交，运行以下命令：</p><div class="hextra-code-block hx:relative hx:mt-6 hx:first:mt-0 hx:group/code" style="box-sizing: border-box; border: 0px solid; margin: 24px 0px 0px; padding: 0px; position: relative; --tw-leading: calc(.25rem*5); font-size: 0.9em; line-height: 20px;"><div style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><div class="highlight" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><pre tabindex="0" class="chroma" style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 16px; padding: 0px; font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-feature-settings: normal; font-variation-settings: normal; font-size: 0.9em; background-color: oklab(0.498133 -0.0388561 -0.17732 / 0.05); overflow-x: auto; --tw-font-weight: 500; font-weight: 500; -webkit-font-smoothing: auto; border-radius: 12px; padding-inline: 16px; padding-block: 16px;"><code class="language-shell" data-lang="shell" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-feature-settings: normal; font-variation-settings: normal; font-size: 1em;"><span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; display: flex;"><span class="cl" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;">git submodule update --remote themes/hextra</span></span></code></pre></div></div><div class="hextra-code-copy-btn-container hx:opacity-0 hx:transition hx:group-hover/code:opacity-100 hx:flex hx:gap-1 hx:absolute hx:m-[11px] hx:right-0 hx:top-0" style="box-sizing: border-box; border: 0px solid; margin: 11px; padding: 0px; position: absolute; top: 0px; right: 0px; display: flex; gap: 4px; opacity: 0; transition-property: color, background-color, border-color, outline-color, text-decoration-color, fill, stroke, --tw-gradient-from, --tw-gradient-via, --tw-gradient-to, opacity, box-shadow, transform, translate, scale, rotate, filter, -webkit-backdrop-filter, backdrop-filter, display, visibility, content-visibility, overlay, pointer-events; transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1); transition-duration: 0.15s;"><button class="hextra-code-copy-btn hx:group/copybtn hx:cursor-pointer hx:transition-all hx:active:opacity-50 hx:bg-primary-700/5 hx:border hx:border-black/5 hx:text-gray-600 hx:hover:text-gray-900 hx:rounded-md hx:p-1.5 hx:dark:bg-primary-300/10 hx:dark:border-white/10 hx:dark:text-gray-400 hx:dark:hover:text-gray-50" title="复制代码" style="box-sizing: border-box; border: 1px solid oklab(0 0 0 / 0.05); margin: 0px; padding: 6px; font: inherit; letter-spacing: inherit; color: oklch(0.446 0.03 256.802); opacity: 0.85; background-color: oklab(0.498133 -0.0388561 -0.17732 / 0.05); border-radius: 6px; appearance: button; cursor: pointer; transition-property: all; transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1); transition-duration: 0.15s; --tw-backdrop-blur: blur(12px); backdrop-filter: blur(12px);"><div class="hextra-copy-icon hx:group-[.copied]/copybtn:hidden hx:pointer-events-none hx:h-4 hx:w-4" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; pointer-events: none; height: 16px; width: 16px;"><svg fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"></path></svg></div></button></div></div><p style="box-sizing: border-box; border: 0px solid; margin: 24px 0px 0px; padding: 0px; --tw-leading: calc(.25rem*7); line-height: 28px;">更多详情请参阅<a href="https://git-scm.com/book/en/v2/Git-Tools-Submodules" target="_blank" rel="noopener" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 107, 230); text-decoration-line: underline; text-decoration-thickness: from-font; text-decoration-style: inherit; text-decoration-color: inherit;">Git子模块<svg class="hx:inline hx:rtl:rotate-270 hx:align-baseline" height="1em" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="m9.1716 7.7574h7.0711m0 0v7.0711m0-7.0711-8.4853 8.4853" stroke-linecap="round" stroke-linejoin="round"></path></svg></a>。</p></div></details>

## 更多

探索以下部分以开始添加更多内容：

[组织文件](https://imfing.github.io/hextra/zh-cn/docs/guide/organize-files)[配置](https://imfing.github.io/hextra/zh-cn/docs/guide/configuration)[Markdown](https://imfing.github.io/hextra/zh-cn/docs/guide/markdown)

最后更新于 September 6, 2025

[文档](https://imfing.github.io/hextra/zh-cn/docs/)[指南](https://imfing.github.io/hextra/zh-cn/docs/guide/)

[由 Hextra 驱动](https://github.com/imfing/hextra)

