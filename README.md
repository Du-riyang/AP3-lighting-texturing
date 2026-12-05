# AP3・光照与纹理场景（Lighting & Texturing Scene）

一个用 **WebGL 2.0 + Three.js** 手写着色器实现的室内小场景：客厅一角里摆放着木桌、沙发、金属球、装饰方块、绿植和落地灯，方向光与点光源共同照明，地面接收阴影。所有物体都使用自写的 Phong 着色器渲染，光照参数可通过右上角面板实时调节，点击物体即可拾取并高亮。



![整体场景](screenshots/01-overview.png)



***

## 目录



* [1. 项目概况](#1-项目概况)

* [2. 运行方法](#2-运行方法)

* [3. 操作说明](#3-操作说明)

* [4. 场景组成](#4-场景组成)

* [5. 实现要点](#5-实现要点)

* [6. 运行截图](#6-运行截图)

* [7. 文件结构](#7-文件结构)

* [8. 需求对照（自检）](#8-需求对照自检)

* [9. 参考资料](#9-参考资料)



***

## 1. 项目概况



| 项目    | 内容                                                            |
| ----- | ------------------------------------------------------------- |
| 课程作业  | AP3・光照与纹理场景（对应教材 Ch6–Ch8）                                     |
| 技术栈   | 原生 HTML/CSS/JavaScript + WebGL 2.0（Three.js 0.170 作为渲染与场景管理库） |
| 着色器   | 顶点 / 片元着色器手写 Phong 模型（`THREE.ShaderMaterial`）                 |
| 运行方式  | 纯静态页面，无构建步骤，任意静态服务器即可运行                                       |
| 单文件实现 | `index.html`（约 1460 行，含样式、着色器、场景、面板、交互）                        |

功能一览：



* 25 个网格组成的室内场景，方向光 + 点光源两种光源

* 手写 Phong 着色器，环境 / 漫反射 / 镜面三分量独立开关与参数调节

* 程序化生成的木纹位图纹理（`CanvasTexture` + UV 采样）

* 立方体环境贴图（cubemap）反射，作用于金属球

* 阴影贴图：FBO + 深度纹理的两遍渲染，分辨率 / 正交范围 / 深度偏移可在面板实时调节

* 鼠标拾取（Raycaster）：选中高亮、显示物体名称，参数面板随即切换为该物体的材质参数

* OrbitControls 交互：旋转 / 缩放 / 平移



***

## 2. 运行方法

### 2.1 本地运行（推荐）

由于页面使用 ES Module 与 `importmap`，**不能直接双击&#x20;**`index.html`（`file://` 协议下模块加载会被浏览器的 CORS 策略拦截），需要通过静态服务器访问。

任选一种方式，在 `index.html` 所在目录打开终端：



```
# 方式一：Python
python -m http.server 8000

# 方式二：Node.js
npx serve -l 8000

# 方式三：VS Code 插件 Live Server，右键 index.html → Open with Live Server
```

然后浏览器访问 [http://localhost:8000/](http://localhost:8000/)。

### 2.2 部署到公网（GitHub Pages，提交用）

作业要求提交一个**能直接从公网打开的 URL**。本项目是纯静态页面，没有构建步骤，用 GitHub Pages 托管最省事：



1. 在 GitHub 新建一个仓库（例如 `ap3-lighting-texturing`），**不要**勾选自动生成 README / .gitignore；

2. 在 `index.html` 所在目录打开终端，把代码推上去：



```
git init
git add index.html README.md screenshots assets
git commit -m "AP3: lighting and texturing scene"
git branch -M main
git remote add origin https://github.com/<用户名>/ap3-lighting-texturing.git
git push -u origin main
```

3. 打开仓库 **Settings → Pages**，`Source` 选 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`，保存；

4. 等 1–2 分钟（首次发布需要构建），访问 `https://<用户名>.github.io/ap3-lighting-texturing/` 就是可运行地址，把它写进提交说明。



几个容易踩的点：



* 仓库得是 **Public**（私有仓库需要 GitHub Pro 才能开 Pages）；

* 入口文件必须叫 `index.html` 且位于仓库根目录，否则访问根路径会 404；

* 路径大小写敏感：`screenshots/`、`assets/` 一旦改名，README 里的图片就会失效；

* 上面的 `git add` 只添加交付所需文件，`_backup/` 这类本地备份不会被推上去；

* 除 GitHub Pages 之外，Vercel / Netlify / 校园主页 / 任意对象存储都可以直接把整个目录当作静态站点根目录托管。

### 2.3 打包 zip（与 URL 一起提交）

把 `index.html`、`README.md`、`screenshots/`、`assets/` 四项打成 zip 即可，`_backup/` 是本地改稿备份，不要打进压缩包。

### 2.4 依赖与浏览器



* Three.js 0.170 通过 jsDelivr CDN 以 `importmap` 引入（`three` 与 `three/addons/`），**首次打开需要联网**；

* 需要支持 WebGL 2.0 的现代浏览器（Chrome / Edge / Firefox / Safari 15+）；

* 其余纹理、环境贴图全部在运行时用 Canvas 程序化生成，不依赖外部图片文件。



***

## 3. 操作说明



| 操作                                  | 效果                            |
| ----------------------------------- | ----------------------------- |
| 鼠标左键拖动                              | 环绕旋转视角（OrbitControls）         |
| 鼠标滚轮                                | 推拉缩放                          |
| 鼠标右键拖动                              | 平移场景                          |
| 单击物体                                | 拾取选中，物体被黄色包围盒高亮，左下角面板显示当前选中对象 |
| 点击空白处                               | 取消选中                          |
| 右上「Ambient / Diffuse / Specular」勾选框 | 三分量独立开关，可单独观察某一项光照的贡献         |
| 「环境光强度」滑条（0–2）                      | 调节环境项强度                       |
| 「漫反射颜色」取色器                          | 调节漫反射项的色调（默认白色）               |
| 「镜面强度」滑条（0–2）                       | 调节高光强弱                        |
| 「高光指数」滑条（2–128）                     | 调节高光收敛程度（越大越锐）                |
| 「阴影开关」勾选框                            | 打开 / 关闭阴影贴图，用于对照有、无间接光照效果        |
| 「阴影分辨率」下拉（512 / 1024 / 2048）          | 更换阴影 FBO 的尺寸，越小锯齿越明显            |
| 「阴影范围」滑条（4–20）                       | 改变阴影正交相机的半边长，范围越小越清晰但覆盖越窄      |
| 「深度偏移」滑条（0–0.02）                      | 调节 bias，太小出现自阴影条纹，太大阴影会脱离物体     |
| 左下「暖色材质 / 冷色材质」按钮                   | 把当前选中物体改成暖色或冷色，用于验证拾取与材质联动    |

**参数作用范围**：面板标题下有一行「编辑对象」提示。



* 未选中任何物体时显示 `编辑对象：全部物体`，此时滑条与勾选框写入**所有** Phong 材质，整个场景一起变化；

* 单击选中某个物体后显示 `编辑对象：装饰方块` 之类的名字，同时面板读数切换成该物体当前的材质参数，之后所有调节**只作用于这一个物体**（因此可以把桌面调成高光、把沙发调成哑光），其它物体保持不变；

* 点击空白处取消选中，面板回到「全部物体」，并把读数同步回全局参数。



***

## 4. 场景组成

### 4.1 物体（共 25 个 mesh）



| 物体      | 构造                                             | 材质外观             |
| ------- | ---------------------------------------------- | ---------------- |
| 地面      | `PlaneGeometry(12, 12)`                        | 暖棕色，接收阴影         |
| 后墙 / 左墙 | `BoxGeometry`                                  | 米白色              |
| 桌子      | 桌面 `BoxGeometry(3, 0.2, 1.8)` + 4 条桌腿          | 桌面启用木纹纹理，桌腿为深棕纯色 |
| 沙发      | 底座 + 靠背 + 两个扶手                                 | 灰青色              |
| 金属球     | `SphereGeometry(0.65, 48, 48)`                 | 启用 cubemap 环境反射  |
| 装饰方块    | `BoxGeometry(0.9, 0.9, 0.9)`                   | 陶土色，拾取演示的主要对象    |
| 绿植      | 花盆 `CylinderGeometry` + 7 片叶球                  | 陶红 + 绿色          |
| 落地灯     | 灯座 / 灯杆 `CylinderGeometry` + 灯罩 `ConeGeometry` | 金属感 + 暖黄灯罩       |

### 4.2 光源



| 光源  | 参数                                 | 说明                               |
| --- | ---------------------------------- | -------------------------------- |
| 方向光 | 位置 `(5, 9, 5)`，色 `#ffe0b0`         | 主光，负责场景明暗关系与阴影                   |
| 点光源 | 位置 `(0, 3.5, 0)`，色 `#ffb76b`，距离 12 | 暖色补光，带距离衰减 `1/(1+0.09d+0.032d²)` |

> 着色器里的环境项由 
>
> `uAmbientStrength`
>
>  直接控制，场景中的 
>
> `AmbientLight`
>
>  对象只是保留占位，不参与自定义材质的计算。



***

## 5. 实现要点

### 5.1 手写 Phong 着色器

所有物体在场景搭建完成后由 `scene.traverse` 统一替换成自定义 `ShaderMaterial`，颜色取自原材质：



```
scene.traverse(obj => {
  if (!obj.isMesh) return;
  const color = obj.material.color ? obj.material.color.clone() : new THREE.Color(0xffffff);
  obj.material = createPhongMaterial(color);
});
```

片元着色器中的三分量（教材 Ch6）：



```
ambient  = uColor * uAmbientStrength;                      // 环境项：与法线、光源均无关
diffuse1 = uDiffuseColor * uDirLightColor * max(dot(N, L1), 0.0);
diffuse2 = uDiffuseColor * uPointLightColor * max(dot(N, L2), 0.0) * attenuation * 2.0;
specular = uSpecularStrength * (pow(max(dot(V, R1),0.0), uShininess) * uDirLightColor
                              + pow(max(dot(V, R2),0.0), uShininess) * uPointLightColor * attenuation);
result   = ambient + (diffuse + specular) * shadowFactor;
```



| Uniform                                                    | 来源               | 作用          |
| ---------------------------------------------------------- | ---------------- | ----------- |
| `uColor`                                                   | 物体原色             | 环境项与漫反射项的基色 |
| `uDiffuseColor`                                            | 面板「漫反射颜色」        | 漫反射项的色调乘数   |
| `uAmbientStrength`                                         | 面板滑条 0–2         | 环境项强度       |
| `uSpecularStrength`                                        | 面板滑条 0–2         | 镜面强度        |
| `uShininess`                                               | 面板滑条 2–128       | 高光指数        |
| `uAmbientEnabled` / `uDiffuseEnabled` / `uSpecularEnabled` | 三个勾选框（1.0 / 0.0） | 三分量独立开关     |
| `uCameraPosition`                                          | 每帧同步相机位置         | 计算视线向量 `V`  |
| `uDirLightDirection` / `uDirLightColor`                    | 方向光              | 主光方向与颜色     |
| `uPointLightPosition` / `uPointLightColor`                 | 点光源              | 补光位置与颜色     |

**三分量对比**（四张图统一使用 镜面强度 1.5、高光指数 8，便于观察高光范围）：



| 只开环境 Ambient                         | 只开漫反射 Diffuse                        |
| ------------------------------------ | ------------------------------------ |
| ![](screenshots/07-ambient-only.png) | ![](screenshots/08-diffuse-only.png) |
| 画面只剩平涂的基色，没有任何明暗与体积感                 | 出现明确的受光面 / 背光面，但材质表面毫无光泽             |



| 只开镜面 Specular                                    | 三分量全开                                  |
| ------------------------------------------------ | -------------------------------------- |
| ![](screenshots/09-specular-only.png)            | ![](screenshots/10-all-components.png) |
| 只有反射方向对准视点的位置有高光，其余全黑；球体上的图案来自环境贴图，与 Phong 镜面项无关 | 环境 + 漫反射 + 镜面叠加，得到完整的三维观感              |

结论：环境项决定「暗部不会全黑」，漫反射项决定「形状与朝向」，镜面项只决定「材质的光泽感」，三者缺一不可。

### 5.2 普通纹理：木纹与 UV 数据流

木纹不是外部图片，而是用 2D Canvas 逐像素生成的 512×512 位图：



```
const wave = Math.sin(y * 0.105 + Math.sin(x * 0.018) * 2.2) * 10;  // 年轮波纹
const fine = Math.sin(y * 0.42 + x * 0.012) * 4;                    // 细纹理
const knot = Math.exp(-(((x - 350) / 42) ** 2 + ((y - 245) / 20) ** 2)) * 24; // 结疤
// R/G/B = (151, 105, 67) 三个通道按不同系数叠加 grain
```

生成的 `CanvasTexture` 设置 `RepeatWrapping` 与 `repeat.set(2, 1)`，只对桌面启用（`uUseTexture = 1.0`）：



![UV 数据流](assets/uv-flow.svg)

数据流为：**顶点属性&#x20;**`uv`**&#x20;→ 光栅化插值成&#x20;**`vUv`**&#x20;→ 片元&#x20;**`texture2D(uTexture, vUv)`**&#x20;→ 乘到光照结果**。



* `BoxGeometry` 每个面都有独立的 `(0,0)–(1,1)` UV，木纹实际只作用在 +Y 顶面，其余五面保持纯色；

* 纹理只改变反照率，不参与法线计算，所以木纹不会改变高光位置；

* `repeat(2,1)` 让同一张位图沿桌面长边平铺两次，接缝由 `RepeatWrapping` 处理。

原始贴图（512×512）：`assets/wood-texture-map.png`

### 5.3 环境贴图（cubemap）

用 6 张 256×256 的 Canvas 画面组成 `CubeTexture`（顶面偏亮、底面偏冷、侧面各有一块 "窗户" 亮区），只赋予金属球：



```
vec3 R = reflect(-V, N);
vec3 envColor = textureCube(uEnvMap, R).rgb;
result = mix(result, envColor, uUseEnvMap * 0.82);
```

球体表面会随视角变化映射出房间的 "窗户" 与地面色带，形成金属镜面观感（见图 04）。

### 5.4 阴影贴图：两遍渲染



![阴影两遍渲染](assets/shadow-two-pass.svg)



1. **第一遍（光源视角）**：用一台正交相机 `OrthographicCamera(-range, range, range, -range, 0.1, 40)` 放在方向光位置，`scene.overrideMaterial = MeshDepthMaterial` 把场景深度画进 `WebGLRenderTarget(size × size)` 的 `DepthTexture`；同时算出 `shadowMatrix = 偏置矩阵 × 投影 × 视图`。尺寸与正交范围不写死，而是由 `shadowSettings = { size, range, bias }` 统一描述，`createShadowTarget(size)` 按当前尺寸建 FBO。

2. **第二遍（主相机）**：顶点着色器输出 `vShadowCoord = uShadowMatrix * worldPosition`，片元着色器把它透视除法后与深度纹理比较：



```
float closestDepth = texture2D(uShadowMap, shadowCoord.xy).r;
float currentDepth = shadowCoord.z;
return (currentDepth - uShadowBias > closestDepth) ? 0.42 : 1.0;  // uShadowBias 由面板的「深度偏移」控制
```



1. `shadowFactor` 乘在 `diffuse + specular` 上（环境项不受影响，避免阴影里全黑）。

**面板调节与观察**：面板下方的 `Shadow Map 阴影` 区块把两遍渲染的三个关键参数开放出来，改动即时生效，不需要刷新页面。



| 控件                | 改的是什么                                     | 现场演示时可以这样看                              |
| ----------------- | ----------------------------------------- | --------------------------------------- |
| 阴影开关（checkbox）    | 所有材质的 `uShadowEnabled`                   | 关掉后投影立刻消失，用于对照「有阴影才有的体积感」               |
| 阴影分辨率 512/1024/2048 | 调用 `setShadowMapSize()` 重建 FBO 并把新的 `depthTexture` 挂到所有材质 | 选 512 时投影边缘出现明显的方块状阶梯（见下图），选 2048 后边缘变细腻 |
| 阴影范围 4–20        | `setShadowRange()` 改正交相机的 `left/right/top/bottom` 并 `updateProjectionMatrix()` | 拉到 4 时纹素变密、阴影更锐利，但物体一旦超出范围阴影就会消失（漏光 / 缺角） |
| 深度偏移 0–0.02      | 写进片元的 `uShadowBias`                       | 调到 0 时桌面出现斜向条纹（shadow acne），调到 0.02 时投影与物体之间出现悬空缝隙 |

`bias` 太小会出现自阴影条纹，太大则阴影会「脱离」物体；本次实现未做 PCF 多次采样，阴影边缘是硬的，因此分辨率对锯齿的影响非常直观。



阴影分辨率对比（范围同为 10，左为 512、右为 1024）：



| 512（锯齿明显）                                | 1024（默认）                                |
| --------------------------------------- | --------------------------------------- |
| ![](screenshots/05c-shadow-512.png)     | ![](screenshots/05-shadow-on.png)       |

阴影开关对比（第二张为 `uShadowEnabled = 0` 的对照）：



| 开启阴影                              | 关闭阴影                                |
| --------------------------------- | ----------------------------------- |
| ![](screenshots/05-shadow-on.png) | ![](screenshots/05b-shadow-off.png) |

### 5.5 拾取、高亮与材质联动



```
// 按下与松开之间位移超过 5px 视为拖动场景，不触发拾取
if (Math.hypot(dx, dy) > 5) return;

pointer.x =  ((event.clientX - rect.left) / rect.width)  * 2 - 1;
pointer.y = -((event.clientY - rect.top)  / rect.height) * 2 + 1;
raycaster.setFromCamera(pointer, camera);

const hit = raycaster.intersectObjects(scene.children, true)
                     .find(item => item.object.isMesh && item.object.material);
selectObject(hit ? hit.object : null);
```



* 高亮用 `BoxHelper`（`0xffd166` 黄色包围盒，`depthTest = false`、`renderOrder = 999`），保证被物体挡住时依然可见；

* 每个 mesh 在建模时都写了 `name`（`地面` / `桌面` / `金属球` / `装饰方块` / `灯罩` …），左下角面板直接显示 `当前选中：装饰方块`，不再是笼统的 "场景物体"；

* 拾取后参数面板**切换为该物体的材质参数**：



```
selectedObject = object;
targetMaterial = object && object.material && object.material.uniforms ? object.material : null;
if (targetMaterial) syncPanel(targetMaterial);   // 勾选框、滑条、取色器 ← 该物体的 uniform

// 之后所有面板操作都只写这一个材质
function editTargets() {
  return targetMaterial ? [targetMaterial] : phongMaterials;
}
```

`syncPanel()` 负责反向同步（`uAmbientEnabled` → 勾选框、`uSpecularStrength` → 滑条、`getHexString()` → 取色器），所以选中不同物体时面板读数会跳成各自的数值，而不是停在全局默认值上。

* 左下角面板还可通过 "暖色材质 / 冷色材质" 按钮直接改写该物体的 `uColor`；

* 用 5px 位移阈值区分 "点击拾取" 与 "拖动旋转"，避免转视角时误选。



***

## 6. 运行截图



| 编号           | 内容                                       |
| ------------ | ---------------------------------------- |
| 01           | 整体场景：木桌、沙发、金属球、装饰方块、绿植、落地灯与地面阴影          |
| 02           | Phong 控制面板：三分量开关 + 四项参数 + Shadow Map 区块 |
| 03           | 木纹近景：桌面顶面与桌沿的年轮纹理                        |
| 04           | 环境反射：金属球映射出房间的窗户亮区与地面色带                  |
| 05 / 05b     | 阴影贴图开 / 关对比（由面板阴影开关切换）                   |
| 05c          | 阴影分辨率 512：投影边缘出现明显台阶，用于说明面板可调             |
| 06           | 拾取：点击装饰方块后出现黄色包围盒，左下角显示物体名称              |
| 06b          | 拾取后面板切换为「编辑对象：装饰方块」                      |
| 06c          | 只改选中物体：方块被单独调成红棕色，其余物体不受影响               |
| 07–10        | Phong 三分量四种组合对比                          |

**02・Phong 控制面板**



![Phong 控制面板](screenshots/02-phong-panel.png)

**03・木纹近景**



![木纹纹理](screenshots/03-wood-texture.png)

**04・环境反射**



![环境反射](screenshots/04-env-reflection.png)

**06・拾取与高亮**



![拾取高亮](screenshots/06-picking.png)

**06b・拾取后面板切换为该物体的材质参数**



![面板跟随选中物体](screenshots/06b-picking-panel.png)

**06c・只改选中物体：方块单独染成红棕色，桌面与沙发不受影响**



![只影响选中物体](screenshots/06c-picking-edit.png)



***

## 7. 文件结构



```
AP3/
├── index.html                     # 全部实现（样式 + 着色器 + 场景 + 交互）
├── README.md                      # 本文档
├── screenshots/                   # 运行截图
│   ├── 01-overview.png
│   ├── 02-phong-panel.png
│   ├── 03-wood-texture.png
│   ├── 04-env-reflection.png
│   ├── 05-shadow-on.png
│   ├── 05b-shadow-off.png
│   ├── 05c-shadow-512.png
│   ├── 06-picking.png
│   ├── 06b-picking-panel.png
│   ├── 06c-picking-edit.png
│   ├── 07-ambient-only.png
│   ├── 08-diffuse-only.png
│   ├── 09-specular-only.png
│   └── 10-all-components.png
└── assets/
    ├── uv-flow.svg                # UV 数据流示意
    ├── shadow-two-pass.svg        # 阴影两遍渲染示意
    └── wood-texture-map.png       # 程序生成的木纹贴图原图
```

`index.html` 内部按注释分区：场景 / 相机 / 渲染器 → 光源 → 阴影 FBO → 木纹贴图 → 环境贴图 → Phong 着色器 → 控制面板绑定 → 建模（地面、墙、桌、沙发、球、方块、植物、灯）→ 材质替换 → 拾取 → 渲染循环。



***

## 8. 需求对照（自检）

| 必做项                                       | 本项目的实现                                                     | 证据                    |
| ----------------------------------------- | ---------------------------------------------------------- | --------------------- |
| 1 场景：≥5 物体、≥2 光源（方向光 + 点光）、地面接阴影          | 25 个 mesh；`DirectionalLight` + `PointLight`（带距离衰减）；`floor.receiveShadow` | 01、05               |
| 2 手写 Phong：四个 uniform + 参数面板 + 三分量开关      | `createPhongMaterial()` 手写顶点 / 片元着色器；右侧面板 4 个控件、3 个勾选框        | 02、07–10              |
| 2 README 附四种组合对比截图                        | 见 5.1 节两张对照表                                                | 07 / 08 / 09 / 10     |
| 3 位图纹理 + UV 展开示意 + 数据流说明                  | Canvas 生成 512×512 木纹 → `CanvasTexture` → `texture2D(uTexture, vUv)` | 03、`assets/uv-flow.svg` |
| 4 立方体环境贴图（cubemap）反射                      | 6 张 256×256 Canvas 组成 `CubeTexture`，只作用于金属球              | 04                    |
| 5 阴影贴图两遍渲染 + **相机参数可经面板调节**               | `updateShadowMap()`：FBO 深度 pass → 主 pass 比较深度；面板提供开关 / 分辨率 / 范围 / bias | 02、05、05b、05c        |
| 6 拾取 + 高亮 + **面板切换为该物体材质参数**              | `Raycaster` 求交 → `BoxHelper` 高亮 + 物体名 → `syncPanel()` 同步读数，后续调节只作用于该物体 | 06、06b、06c            |

选做项（E1 法线贴图 / E2 点光阴影或透明混合 / E3 Blinn–Phong 或卡通着色）本次未实现，保持基线范围。

***

## 9. 参考资料



* Angel & Shreiner, *Interactive Computer Graphics*, 8th ed.


  * Ch6：光照模型（Phong 三分量、材质参数）

  * Ch7.6：环境贴图与反射

  * Ch8.8：阴影贴图

  * Ch3.9：拾取

* Three.js 官方文档：`ShaderMaterial`、`WebGLRenderTarget`、`DepthTexture`、`CubeTexture`、`Raycaster`、`BoxHelper`、`OrbitControls`

* 项目代码为独立撰写；木纹与环境贴图均为运行时程序化生成，未使用外部图片资源。