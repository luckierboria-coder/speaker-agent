# CAD / 几何交换 — 声学优先

状态：仅规格，未实现导入/导出。

## 范围
现有 CAD 工作流及源图纸修订保持权威。首批几何接口描述辐射振膜、防尘帽、折环、机械框架/障板开口、声腔及边界几何。磁钢几何延后。

## 参数化表示
- 传统轴对称单元使用右手局部 r-z 坐标：r 从轴起，z 朝指定声学正面。完整三维单元用 XYZ，声明变换。
- 保存有效辐射面积 Sd 及其来源几何或测量；不假定标称外径等于 Sd。
- 区分活塞近似（有效面积及假定速度）与真实音盆形状、模态及结构网格。
- 保存前/后辐射区域、障板尺寸及夹具 ID；其决定输出，不可从比较中省略。
- 定义尺寸图纸和 DXF 轮廓导入接口（兼容 AutoCAD 2022），后续按已安装 CAD 支持 STEP/IGES。

## 交换检查
- 记录图纸来源、单位、坐标映射、比例及源哈希。
- 使用声明的 DXF 实体与零件/图层映射。拒绝未闭合/自交轮廓、不支持的三维实体及静默镜像。
- 宣称实体适配前验证声学运动件与框架间隙满足预期位移。
- 对比预览显示导入源和生成几何叠加，供工程师批准。

## 输出
规范化几何配置、验证报告、可追溯导入图纸引用及未来供工程师 FEM/BEM 求解器使用的几何输入。不能仅凭此变换宣称可制造。

---

# CAD / Geometry Interchange — Acoustic First

Status: specification only; import/export not implemented.

## Scope
Existing CAD workflows and source drawing revisions remain authoritative. The first geometric interfaces describe the radiating diaphragm, dustcap, surround, mechanical frame/baffle opening, acoustic cavities and boundary geometry. Magnet geometry is deferred.

## Parametric representation
- Right-handed local r-z coordinates for axisymmetric conventional drivers: r from axis, z toward designated acoustic front. Full 3D drivers use XYZ, with a declared transform.
- Store effective radiating area Sd and the geometry or measurement from which it was derived; do not assume nominal outer diameter is Sd.
- Distinguish piston approximation (effective area and assumed velocity) from actual cone shape, mode shapes and structural mesh.
- Store front/rear radiation regions, baffle size and test fixture IDs. These determine output and cannot be omitted in comparisons.
- Define interfaces to import dimensional drawing and DXF profiles (AutoCAD 2022 compatible), and later STEP/IGES where the installed CAD allows.

## Interchange checks
- Record drawing provenance, units, coordinate mapping, scale and source hash.
- Use declared DXF entities and part/layer mapping. Reject open/self-intersecting profiles, unsupported 3D entities and silent mirrored geometry.
- Validate gap between acoustic moving components and the frame for expected displacement before claiming physical fit.
- Comparison previews must show the imported source and generated geometry overlay, subject to engineer approval.

## Outputs
A normalized geometric configuration, validation report, traceable imported drawing references and later geometry input for the engineer's existing FEM/BEM solver. Do not claim manufacturability from this transform alone.
