---
title: "Design of an augmented reality display based on polarization grating"
icon: note-sticky
---

::: details Chinese Translation
# 基于偏振光栅的增强现实显示器设计

**Renjie Xia（夏人杰），Changshun Wang（王长顺）†，Yujia Pan（潘雨佳），Tianyu Chen（陈天宇），Ziyao Lyu（吕子瑶），and Lili Sun（孙丽丽）**

上海交通大学 物理与天文学院，先进光通信系统与网络国家重点实验室，上海 200240，中国

\* 基金项目：国家自然科学基金（National Natural Science Foundation of China，Grant No. 11574211）。　† 通讯作者：cswang@sjtu.edu.cn

**原文：** Xia et al., "Design of an augmented reality display based on polarization grating," *Chinese Physics B*, Vol. 28, No. 7 (2019) 074201. [DOI: 10.1088/1674-1056/28/7/074201]

收稿日期 2019 年 1 月 27 日；修订稿收稿 2019 年 4 月 3 日；在线发表 2019 年 5 月 31 日。

---

## 摘要

本文提出一种新的增强现实（augmented reality, AR）显示光学系统。该系统主要包括光线偏转器（ray deflector）、耦合输入光栅（coupling input grating）、光波导（optical waveguide）和耦合输出光栅（coupling output grating）。光线偏转器与耦合输入光栅均基于偏振光栅（polarization grating）的衍射特性设计，而耦合输出光栅为布拉格反射光栅（Bragg reflection grating）。与其他 AR 方案相比，该 AR 光学系统不仅将投影器（projection）数量从两个减少到一个，还提高了光耦合进入光波导的效率。其耦合输入结构利用偏振光栅的单级衍射（single-order diffraction）特性降低了能量损失。光线偏转器利用偏振光栅的偏振选择性（polarization selectivity）以及扭曲向列液晶层（twisted nematic liquid crystal layer）的旋光特性（rotating light characteristics）实现光束偏转。本文通过实验与理论验证了整个光学系统的工作原理。

**关键词：** 增强现实（augmented reality, AR）；偏振光栅（polarization grating）；偶氮液晶（azo liquid crystal）

**PACS：** 42.40.Eq，42.40.Ht，42.40.My

---

## 1 引言

增强现实（augmented reality, AR）技术作为当前的研究热点，吸引了众多研究者的关注。[1–5] 它利用专门设计的光学系统，将计算生成的图像投射到人眼，使观察者在观察真实事物的同时也能看到计算机生成的虚像（virtual image），从而增强人类的视觉体验。通过将真实世界与虚拟世界连接起来，AR 技术在医疗（medical treatment）、通信（communication）、维护（maintenance）和娱乐（entertainment）等诸多领域具有广阔而显著的应用前景。[6,7] 目前，该技术通常以可穿戴头盔（wearable helmet）或智能眼镜（smart glasses）的形式存在。[8,9] 科学家们提出了许多硬件方案并设计了各种光学系统，以将这一技术付诸实践。[10–15] 这些方案包括反射棱镜（reflection prisms）、自由曲面（free-form surfaces）、全息光栅波导（holographic grating waveguides）、[16] 指向性光源（pointing light sources），[17] 光场技术（optical field technology）等。[18,19] 例如，Liu 等人[20] 提出了一种将平面玻璃与透镜阵列全息光学元件（holographic optical element）结合的彩色透明屏幕，用于二维图像的透明显示。Wang 等人[21] 提出了一种具有自由曲面元件的光学透视式头戴显示器（optical see-through head-mounted display），其对角视场角（field of view, FoV）为 $50^\circ$。Gao 等人[22] 提出并开发了一种基于全息光栅滤波器（holographic grating filter）波前调制（wavefront modulation）的真正透视式三维头戴显示系统。Kim 等人[23] 开发了一种多焦点（multi-focus）三维显示器，可提供完整的视差（parallax）单眼深度线索（monocular depth cues），并用最少量的视差图像实现了全向聚焦（omni-directional focus）；该显示系统的关键因素是一个倾斜排布的发光二极管（light-emitting diode, LED）光源阵列。这些方案都有许多共同的瓶颈需要克服，例如视角小、视场内图像亮度低、图像无法缩放（non-zoom）以及待机时间过短等。

为提高耦合效率（coupling efficiency），Lee 等人开发了一种紧凑轻量化的 AR 显示光学系统，利用 Pancharatnam–Berry 光学元件（Pancharatnam–Berry optical elements）作为偏转器（deflector）或透镜（lens），以呈现带有深度信息的图像。[24] 为了解决 AR 光学系统光耦合效率低所导致的低亮度与短待机时间之间的矛盾，我们提出了一种基于偏振光栅（polarization grating）的 AR 光学系统。该系统能够显著提高进入光波导（optical waveguide）的光耦合效率。同时，利用时分复用（time division multiplexing）原理，可将微投影器（microprojection）的数量从两个减少为一个，从而大幅降低使用透视眼镜（see-through glasses）时的能耗。

对偏振光栅的研究已有三四十年的历史。由于偶氮材料（azo materials）的光致异构化（photoisomerization），偏振光栅主要以偶氮材料作为基底，人们已对其各种物理与化学性质进行了大量研究。[25–31] 偏振光栅已被广泛应用于光逻辑计算（optical logic calculations）、光开关（optical switches）和光信息存储（optical information storage）等领域。[32–36] 这些应用基本上都归因于偏振光栅的衍射特性（diffraction characteristics）。本文提出了一种基于偏振光栅的光学系统，通过实验与理论论证了其工作原理；我们记录了偏振光栅并研究了其衍射模式（diffraction mode）；为确保该光学系统在实际中的可行性，还研究了入射角（incident angle）与衍射角（diffraction angle）之间的关系，以及入射角与衍射效率（diffraction efficiency）之间的关系。

---

## 2 光学系统原理

偏振光栅（polarization grating）通过正交偏振干涉（orthogonal polarization interference）记录而成，通常分为正交线偏振光栅（orthogonal linear polarization grating）和正交圆偏振光栅（orthogonal circular polarization grating）。本文使用的是正交圆偏振光栅，它记录的是左旋圆偏振（left-handed circular polarization）与右旋圆偏振（right-handed circular polarization）光的干涉光场（interference light field）。该光栅会随入射光的偏振态（polarization state）不同而有不同衍射模式，其衍射原理示意如图 1 所示。可以看到，根据入射光的偏振态，存在三种衍射模式。当入射光为 S 线偏振（S-linearly polarized）或 P 线偏振（P-linearly polarized）时，会同时产生 $-1$ 级和 $+1$ 级衍射，如图 1(a) 和图 1(b) 所示。当入射光为左旋圆偏振时，只产生 $-1$ 级衍射，如图 1(c) 所示。进一步地，如图 1(d) 所示，当入射光为右旋圆偏振时，只产生 $+1$ 级衍射。如果光栅薄膜厚度 $L$、其光学各向异性（optical anisotropy）$\Delta n$ 与入射光波长 $\lambda$ 满足半波条件（half-wave condition）

$$L\Delta n = \lambda/2,$$

则理论上衍射效率可达 100%。

**图 1：** 正交圆偏振光栅的衍射特性示意图。入射光分别为 (a) S 线偏振、(b) P 线偏振、(c) 左旋圆偏振、(d) 右旋圆偏振。

基于偏振光栅的衍射特性与扭曲向列液晶（twisted nematic liquid crystals）的旋光特性，我们提出了一种新的 AR 光学系统，其结构示意如图 2 所示。

**图 2：** 光学系统结构示意图。PG1、PG2、PG3 和 PG4 表示四个具有不同光栅周期（grating period）和薄膜厚度的偏振光栅。

该 AR 光学系统基于时分复用（time division multiplexing）原理，因此只需要一个微投影器（microprojection）。我们假设微投影器发出的投影光为 S 线偏振光，它首先通过系统中的扭曲向列液晶盒（twisted nematic liquid crystal cell）。液晶盒上下两侧覆盖有透明电极层（transparent electrode layers），加电压后可在液晶盒内形成垂直电场（vertical electric field）。当透明电极层不加电压时，盒内没有电场；光通过液晶盒时，其线偏振方向会旋转 $90^\circ$，即从 S 线偏振变为 P 线偏振。P 线偏振光经过消色差四分之一波片（achromatic quarter-wave plate）后变为左旋圆偏振光。左旋圆偏振光入射到偏振光栅 PG1 上产生 $-1$ 级衍射。由于偏振光栅的衍射角与波长有关，白光会被衍射成红、绿、蓝三束光。由于三束光的衍射角不同，它们分别入射到对应光波导上的偏振光栅（PG4、PG3、PG2）。每束光经相应偏振光栅衍射后进入各自的光波导（optical waveguide），并在波导中通过全反射（total reflection）向前传播。最后，三束光经相应的耦合输出光栅（coupled output grating）从光波导中射出，并投射到人的左眼。

若在透明电极层上加电压，则液晶盒内存在垂直电场，盒内液晶分子的长轴将平行于电场排列。此时扭曲向列液晶的旋光特性消失，光通过液晶盒时其线偏振态不再改变，即 S 线偏振光通过液晶盒后仍为 S 线偏振。随后 S 线偏振光经过消色差四分之一波片后变为右旋圆偏振光；右旋圆偏振光入射到偏振光栅 PG1 上产生 $+1$ 级衍射。类似地，由于偏振光栅的衍射角与波长有关，入射白光同样被分为红、绿、蓝三束光，光的传播路径与上述相同，最终进入右眼。当透明电极层不加电压时，投影器应加载物体的左视图（left view）图像；当加电压时，则加载物体的右视图（right view）图像。通过控制扭曲向列液晶盒的电压开关，即可控制图像的出射方向，实现三维显示（three-dimensional display）。

---

## 3 实验与理论

### 3.1 偏振光栅的记录与研究

为验证该光学系统的工作原理，我们制备（写入）了偏振光栅。我们选用偶氮聚合物液晶薄膜（azo polymer liquid crystal film）作为光栅基底，膜厚约为 $20\,\mu\text{m}$，其稳定性良好，可长时间保存记录的光栅。偏振光栅实际上记录的是偏振光的干涉光场。为便于后续光栅写入，我们首先研究了偶氮液晶的光致双折射（photoinduced birefringence）与泵浦光（pump light）作用时间的关系，如图 3 所示。从图 3 可以看出，当泵浦光开启时，偶氮液晶的光致双折射迅速增大，数分钟后达到最大值并保持稳定；当泵浦光关闭时，双折射略有下降并立即趋于稳定。由数据可知，该偶氮液晶聚合物具有明显的光致双折射效应，适合用于记录光栅。记录光栅与探测光栅衍射光的实验光路分别如图 4 所示。

**图 3：** 偶氮液晶的光致双折射曲线，泵浦光功率为 30 mW。

**图 4：** (a) 记录光栅与 (b) 探测光栅衍射光的实验光路。BS 为分光棱镜（spectroscopic prism）；M1、M2、M3 为反射镜；QWP 为四分之一波片（quarter-wave plate）；HWP 为半波片（half-wave plate）；ALCP 为偶氮液晶聚合物薄膜。

实验采用 532 nm 激光器作为记录光（recording light）。首先用分光棱镜将 532 nm 激光分为两束，此时两束光均为 S 线偏振；随后其中一束经过半波片变为 P 线偏振；接着两束光均通过四分之一波片，S 线偏振光变为右旋圆偏振光，P 线偏振光变为左旋圆偏振光。最后，两束正交圆偏振光在偶氮液晶薄膜上发生干涉，记录下干涉光场，得到正交圆偏振光栅。

为验证偏振光栅作为光束偏转器（beam deflector）的功能，我们使用偏振态测量仪（polarization state measure instrument）探测探测光（detection light）与衍射光的偏振态，结果如图 5 所示。探测光采用 632.8 nm 激光器。由图 5 可见：当探测光为 P 线偏振时，存在 $-1$ 级和 $+1$ 级衍射，其中 $-1$ 级衍射光为右旋圆偏振，$+1$ 级衍射光为左旋圆偏振；当探测光为 S 线偏振时，衍射模式与 P 线偏振情形相同。当探测光为左旋圆偏振时，衍射光能量集中在 $-1$ 级，且 $-1$ 级衍射光为左旋圆偏振。当探测光为右旋圆偏振时，衍射光能量集中在 $+1$ 级，$+1$ 级衍射光为左旋圆偏振。图中还可以看到，不同偏振态的探测光入射光栅时总存在零级衍射光（zeroth-order diffraction light），这主要是因为薄膜厚度并未严格满足该波长下的半波条件。若满足该条件，零级衍射光将消失，$-1$ 级或 $+1$ 级的衍射效率理论上可达到 100%。

**图 5：** (a) 偏振光栅的衍射图样；(b) 探测光与衍射光的偏振图样。

### 3.2 光波导的耦合输入结构

本设计中使用的光波导是硅基光波导（silicon based optical wave）。系统耦合输入端（coupling input terminal）的结构如图 6 所示。在图 6 中，光从折射率 $n_0 = 1$ 的空气层入射，随后被偶氮液晶聚合物层（折射率 $n_1 = 1.7$）衍射；衍射光折射进入折射率 $n_2 = 1.5$ 的 $\text{SiO}_2$ 层，最后入射到 $\text{SiO}_2$ 与 Si 层的界面，并折射进入折射率 $n_3 = 3.5$ 的 Si 层。为保证光在硅层中发生全反射（total reflection），角度 $\theta$ 的临界值（critical value）为

$$\theta = \arcsin(n_2/n_3). \quad (1)$$

因此，通过偏振光栅的光的衍射角 $\alpha$ 必须满足

$$\alpha > \arcsin\!\left(n_2 \sin(\pi/2 - \phi)/n_1\right), \quad (2)$$

其中

$$\phi = \arcsin\!\left(n_3 \sin(\pi/2 - \theta)/n_2\right). \quad (3)$$

由于所设计的光学系统需要考虑不同波长光入射偏振光栅时不同的衍射角，我们研究了衍射角与入射角之间的关系，实验结果如图 7 所示。

**图 6：** 光波导耦合输入结构示意图。

在图 7 中，红、绿、蓝三条曲线分别代表三种不同波长的入射光。可以看出，衍射角与入射角呈线性关系（linearly dependent）。在相同入射角下，波长最长的红光其衍射角比波长最短的蓝光大约高 $10^\circ$。衍射角与波长之间的关系可表示为

$$\Lambda \sin\theta = m\lambda_d. \quad (4)$$

对某一特定光栅，光栅周期（grating period）$\Lambda$ 是固定的。我们只研究偏振光栅的 $-1$ 级和 $+1$ 级衍射，因此 $m = \pm 1$。通过改变两束记录光之间的夹角可以改变光栅周期，进而改变衍射角。光栅周期与两束记录光夹角之间的关系可表示为

$$\Lambda = \lambda_p/(2\sin\beta), \quad (5)$$

其中 $\lambda_p$ 为记录光波长，$\beta$ 为两束记录光之间的夹角。以 632.8 nm 红光为例，图 8 研究了衍射效率与入射角的关系。

**图 7：** 入射角与衍射角的关系（447 nm、532 nm 与 632.8 nm 三种波长）。

图 8 给出了红光衍射效率的归一化曲线（normalized curve）。当入射角约为 $-6^\circ$ 时，衍射效率达到最大值，这很可能源于记录光路（recording optical path）的影响。当入射角从 $-6^\circ$ 变化到 $3^\circ$ 时，衍射效率下降至最大值的 80%；因此实际应用中光应以小角度入射。当入射角从 $-6^\circ$ 变化到 $15^\circ$ 时，衍射效率下降至最大值的 50%，因此理论上该系统的有效视场角（effective field of view）约为 $30^\circ$。

**图 8：** 入射角与衍射效率的关系（632.8 nm）。

> 译注：式 (4) 中原文复用 $\theta$ 表示衍射角，与式 (1) 中表示临界角的 $\theta$ 符号相同；式 (5) 按原文排版译为 $\Lambda = \lambda_p/(2\sin\beta)$。

---

## 4 结论

本文提出了一种基于偏振光栅（polarization grating）的新型 AR 显示光学系统。该系统利用偏振光栅的偏振选择性（polarization selectivity），仅需一个微投影器（microprojector）即可向人的左右眼呈现不同图像。同时，在光波导（optical waveguide）的耦合输入结构（coupling input structure）中使用三个偏振光栅，利用偏振光栅的单级衍射（single-order diffraction）特性，可显著提高光耦合进入光波导的效率。光栅厚度应满足相应波长的半波条件（half-wave condition），以实现高衍射效率（diffraction efficiency）。为满足全反射条件 $\theta = \arcsin(n_2/n_3)$，偏振光栅的衍射角还需满足一定条件：

$$\alpha > \arcsin\!\left(n_2 \sin(\pi/2 - \phi)/n_1\right),$$

其中

$$\phi = \arcsin\!\left(n_3 \sin(\pi/2 - \theta)/n_2\right).$$

我们记录了偏振光栅并研究了其衍射模式（diffraction mode）；还研究了入射角与衍射角、入射角与衍射效率之间的关系，以确保该光学系统在实际中的可行性。

---

## 参考文献

（参考文献 [1]–[36] 保持原文格式，此处省略以节省篇幅。）

---

**Chinese Physics B, Vol. 28, No. 7, Article 074201 (2019).**
:::
