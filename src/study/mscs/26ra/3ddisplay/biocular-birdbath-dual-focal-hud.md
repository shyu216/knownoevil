---
title: "A large-aperture biocular virtual reality head-up display system with spatial multiplexing and dual focal planes using birdbath optical structure"
icon: note-sticky
---

::: details Chinese Translation
# 基于鸟浴光学结构、具有空间复用与双焦平面的大孔径双目虚拟现实抬头显示系统

**He Wangᵃ,\* ，Dewen Chengᵃ,ᵇ,\*\* ，Da Wangᵃ ，Ximeng Wangᵃ ，Yongtian Wangᵃ**

ᵃ 北京理工大学 光学与光子学院，混合现实与先进显示北京工程研究中心，北京 100081，中国
ᵇ 北京 Ned+AR 有限公司，北京 100081，中国

\* 通讯作者。　\*\* 通讯作者地址：北京理工大学光学与光子学院混合现实与先进显示北京工程研究中心，北京 100081，中国。
电子邮箱：13611064352@163.com（H. Wang）；cdwlxk@bit.edu.cn（D. Cheng）

**原文：** Wang et al., "A large-aperture biocular virtual reality head-up display system with spatial multiplexing and dual focal planes using birdbath optical structure," *Optics and Lasers in Engineering*, Vol. 192 (2025) 108980. [DOI: 10.1016/j.optlaseng.2025.108980]

收稿日期 2025 年 1 月 5 日；修订稿收稿日期 2025 年 3 月 1 日；录用日期 2025 年 3 月 24 日；在线发表 2025 年 4 月 22 日。

---

## 摘要

空间复用（spatial multiplexing）与双焦平面（dual focal plane）的概念已成为近眼显示（near-eye display）与验光（optometry）领域的一个突出研究焦点。开发一种兼具空间复用与双焦平面能力的大孔径双目（biocular）近眼抬头显示（head-up display）光学装置是一项重大挑战。本研究提出一种基于鸟浴（birdbath, BB）光学结构的大孔径双目近眼抬头显示设计方法。该系统由 10 个光学元件、一块透明液晶显示器（transparent LCD display）以及一块配备专门设计背光（backlight）的高亮度液晶显示器（high-brightness LCD display）组成，用于放大两块液晶显示器所显示的图像。光学系统包括一个分束器（beam splitter）、一个曲面反射镜（curved reflective mirror）、8 片单透镜（single lens）、一块透明液晶显示器，以及一块配备专门设计背光的高亮度液晶显示器；该系统用于放大成对液晶显示器上显示的视觉内容。与传统的多焦距（multifocal）光学方案不同，本文所述的系统放弃了分束（beam-splitting）技术，而是将两块液晶显示器在空间中共轴（co-axial）放置以实现空间复用。同时，两块液晶显示器由同一个背光模块（backlight module）照明。这一方案提高了透明液晶显示器在三维空间中放置的灵活性，同时降低了透明液晶显示器的亮度，以增强该光路中的离焦刺激（defocus stimulation）效果。两个焦平面均基于 5.5 英寸液晶显示器。整个光学系统提供 $30^\circ$ 的对角视场角（field of view, FOV）、$100\text{ mm}\times 70\text{ mm}$ 的眼盒（eye box）以及 $225\text{ mm}$ 的出瞳距离（eye relief）。

**关键词：** 双目（biocular）；双焦距（dual focal）；鸟浴（birdbath, BB）；抬头显示（head-up display）；空间复用（spatial multiplexing）

**缩写：** 近眼显示（near-eye display, NED）；鸟浴（birdbath, BB）；调制传递函数（modulation transfer function, MTF）

---

## 1 引言

近眼显示（near-eye display, NED）器件是通往虚拟世界的关键接口与组件。VR-NED 系统通过将虚拟场景的二维或三维数据投射到眼前一定距离处来增强人类的感知。[1–3] 该技术应用广泛，涵盖医疗（healthcare）、军事（military）、训练（training）、飞行模拟（flight simulation）以及娱乐（entertainment）等多个领域。[4–6] 研究人员利用多种光学技术——包括目镜光学方案（eyepiece optics）、折叠光学（pancake optics）、鸟浴光学（birdbath optics）[7,8]、自由曲面光学（freeform optics）[9–11] 以及超表面（meta-surface）——来制造可穿戴的 VR-NED 设备，其总体目标是打造眼镜形态的装置。大孔径双目（large-aperture biocular）VR-NED 器件是虚拟现实系统中的重要分支，一直是近眼显示领域的关注焦点。与传统的单目（monocular）VR-NED 方案不同，实现双目观察（binocular observation）方案需要集成两套彼此独立的单目 VR-NED 装置，每只眼睛对应一个单目单元。这两套单目 VR-NED 装置的光轴（optical axis）若未对准，会导致明显的眼部不适，包括复视（diplopia）、眼睛不适、疲劳以及深度感知（depth perception）不准确。[12] 相反，大孔径双目 VR-NED 器件使两只眼睛能够同时观察同一条共享光路（shared optical pathway），从而使双目系统只有单一光轴。这种配置显著提升了用户使用时的舒适度。常见的单目 VR-NED、常见的双目 VR-NED 以及大孔径双目 VR-NED 的观察原理示意图如图 1 所示。

**图 1：** 常见的单目 VR-NED、常见的双目 VR-NED 以及双目大孔径 VR-NED 的观察原理示意图。

近年来，近眼显示技术与验光学的交叉，激发了人们对近视控制（myopia control）领域中双焦平面（dual focal plane）光学方案的浓厚兴趣。这一方案因不同屈光度（diopter）水平所引起的离焦刺激（defocus stimulation）而获得了极大的关注。研究表明，近视性离焦（myopia-induced defocus）可有效抑制眼轴伸长（axial elongation），并有可能实现一定程度的眼轴缩短。值得注意的是，中心视野（central visual field）中的正离焦刺激（positive defocus stimulation）比周边视野（peripheral visual field）中的类似刺激更为有效。因此，开发能够针对不同观察深度产生双焦平面的虚拟现实（VR）生态系统，已成为验光学与眼睛健康（ocular wellness）领域的一项普遍需求。在传统的 VR-NED 装置中，图像与观看者之间的观看距离通常由物理屏幕及其相关的观看光学元件决定。因此，在观看传统 VR-NED 图像内容时，人眼的适应机制（adaptive mechanism）倾向于聚焦在单一焦平面上。长期进行这种固定焦距（fixed-focus）观看，会引起眼睛周围的肌肉惯性（muscular inertia），导致眼疲劳、眼轴长度的非生理性变化，以及视物模糊和头痛等潜在的视觉干扰。为实现具有多个焦平面、可适应不同观察深度的 VR 系统，研究人员自 21 世纪初以来提出并广泛研究了具有近似深度模糊（depth blur）的双焦平面显示器（dual focal plane display）。顾名思义，双焦平面显示器产生一系列二维虚像（virtual image），涵盖所需的空间景深（depth of field）。通过提供具有不同深度、不同焦平面的图像，多焦距显示器（multifocal display）对人眼产生离焦刺激效果，如图 2 所示。

**图 2：** 双焦距显示器提供具有不同深度的多个焦平面的图像。

事实上，在验光学领域，采用 VR-NED 技术实现具有双焦平面的空间复用（spatial multiplexing）主要依赖于采用分光方案（optical splitting scheme）的光学配置。其中，三种主流的双焦距光学方案尤为突出：目镜式（eyepiece）[12]、鸟浴式（birdbath）[16] 以及自由曲面棱镜式（freeform prism）[17]。每一种光学结构都是通过在显示器前方加入分束器（beam splitter）或分束棱镜（beam splitter prism）来实现光路分割（optical path segmentation），如图 3 所示。然而，受技术限制，自由曲面棱镜不适用于大孔径双目系统。在设计大孔径双目系统时，目镜光学方案会引入严重的渐晕（vignetting），从而显著损害显示质量。因此，在同时满足大孔径双目与焦平面空间复用要求的情况下，鸟浴 VR-NED 成为更好的选择。尽管如此，由于光路中存在多次反射，鸟浴 VR-NED 的光学效率（optical efficiency）仅为 $12.5\%$。若再加入分束器进行光路分离，光学效率将减半至仅 $6.25\%$，这对大孔径双目 VR-NED 系统的显示质量构成了相当大的挑战。

**图 3：**（a）基于目镜的具有双焦距的空间复用 VR-NED；（b）基于自由曲面棱镜的具有双焦距的空间复用 VR-NED；（c）基于鸟浴的具有双焦距的空间复用 VR-NED。

为解决上述问题，本文提出一种基于鸟浴光学结构、具有空间复用与双焦平面的大孔径双目虚拟现实抬头显示系统。与传统的多焦距光学方案不同，本研究的光学系统不再使用分束方法，而是将两块液晶显示器在物理空间中共轴（co-axial）放置以实现空间复用。同时，两块液晶显示器由统一的背光模块（backlight module）照明。这一方法提高了透明液晶显示器在空间中放置的适应性（adaptability），同时降低透明液晶显示器的显示亮度，以增强该光路的离焦刺激效果。在该方案中，一块透明液晶显示器被放置在中继像面（relay image plane）上，为第一个焦平面提供图像。第二个焦平面则向系统后方偏移，由中间透镜组（middle lens group）、透明液晶显示器与鸟浴光学系统基座共同形成。为增强两个焦平面的图像能量（image energy），采用了一种基于透镜阵列（lens array）与衍射元件（diffractive element）的背光系统。该系统不仅提升了两个焦平面的亮度，还通过精细的设计优化控制背光的定向发射角（directional emission angle），最大限度减小杂散光（stray light）的影响。本文首先介绍双焦平面系统的光学原理，随后对不同焦平面、不同观察深度对应的各条光路的设计、优化与仿真进行了全面讨论。研究进一步阐述了利用透镜阵列增强虚像能量以及管理杂散光的方法。在整个眼睛观察范围内，该系统的成像深度涵盖 $3\text{ m}$ 至 $5\text{ m}$ 的虚像距离（virtual image distance），从而实现离焦刺激。系统视场角扩展至 $30^\circ$，出瞳距离宽裕，达 $225\text{ mm}$，确保了优异的成像质量，有效满足用户的观看需求。

---

## 2 前期研究的基本工作原理

### 2.1 鸟浴（BB）光学方案的基本光学原理

在近眼显示系统中，鸟浴（birdbath, BB）结构是近眼显示器件经常采用的一种光学设计方案，如图 4 所示。[17,18] 该结构因其独特的、形似鸟浴盆的反射式光学构型（reflective optical configuration）而得名，光线在传输到人眼之前会经历多次反射。光在 BB 光学系统中传播时，偏振态（polarization state）会发生变化，这一现象受各光学元件表面膜层排布（film arrangement）的影响，如图 4 所示的光路。圆偏振器（circular polarizer, CP）将来自微显示器（micro-display）的自然光转换为左旋圆偏振光（left-handed circularly polarized light）并入射到分束器（BS）上。穿过 BS 后，反射部分的偏振态发生变化：左旋光（CP-L）转变为右旋光（CP-R）。随后，右旋光（CP-R）在反射镜（mirror）处反射，旋转方向再次改变，回到左旋光（CP-L）。在透过 BS 上的四分之一波片（quarter-wave plate, QWP）后，光被转换为 P 型线偏振光（P-type linearly polarized light）并进入人眼。[16]

**图 4：** BB 光学系统中的偏振态变化及各光学元件表面的膜层构型。

### 2.2 透明液晶显示器

透明液晶屏（transparent LCD screen）的基本概念源于一种不完整或半成品的液晶显示器（liquid crystal display）。这一构想源自一位工程师的创新——去掉传统屏幕背面常见的背光单元（backlight unit）。这一创新带来了一种新的应用模式：显示内容被放置在背光箱（backlight box）内的背光单元与显示层之间。使用箱体是必要的，以便利用其背面作为背光单元；否则屏幕将无法正常显示。

---

## 3 双目鸟浴（BB）VR-NED 的设计流程

### 3.1 离焦刺激光路

在构建离焦刺激光路（defocusing stimulation optical path）时，既往研究表明，BB 系统可通过将共轴折反射系统（coaxial catadioptric system）经分束器（BS）倾斜、再在特定角度放置透镜与微显示器而获得。通过对系统透镜与视场边缘光线之间几何关系的推导与求解，可以定义一个特定的 BB 系统。随后，推导系统中的物理干涉约束（physical interference constraint）。BB 光学系统的物理边界约束点（physical boundary constraint point）如图 5 所示。图中，$H_{epd}$ 表示出瞳直径（exit pupil diameter）在 Y 方向上的尺寸，$L_{erf}$ 表示出瞳距离（eye relief）的长度，$\theta_1$ 表示 Y 方向上的半视场角（half field of view），$\theta_2$ 表示分束器（BS）与竖直方向之间的夹角。[15,16]$P_{R31}$ 表示 Y 方向上最大负视场（$f_{\min}$）对应的最下方光线与 BS 内表面的交点，$P_{R32}$ 表示 Y 方向上最大负视场（$f_{\min}$）对应的下方光线与反射镜（Mirror）内表面的交点。为防止物理结构中反射镜与 BS 发生干涉，二者之间的水平距离 $Z$ 必须超过 $0.5\text{ mm}$，以容纳镜筒结构（barrel structure）所需的厚度。根据几何关系，该距离约束表示为式（1）：

$$L_{R3} = Z_{P_{R32}} - Z_{P_{R31}} = \left(z_{P_{R32}} s_{P_{R32}} f_{\min} r_3\right) - \left(z_{P_{R31}} s_{P_{R31}} f_{\min} r_3\right) > 0.5 \quad (1)$$

$P_{R21}$ 表示 Y 方向上最大正视场（$f_{\max}$）对应的上方光线与反射镜内表面的交点，$P_{R22}$ 表示 Y 方向上最大正视场（$f_{\max}$）对应的上方光线与 BS 内表面的交点。$P_{R22}$ 与反射镜内表面之间的水平距离 $Z$ 可利用式（2）进行约束：

$$Z_{P_{R22}} - Z_{P_{R21}} = L_{R2} \cdot \tan\theta_1$$

$$\Rightarrow L_{R2} = \frac{Z_{P_{R22}} - Z_{P_{R21}}}{\tan\theta_1} = \frac{\left(z_{P_{R22}} s_{P_{R22}} f_{\max} r_2\right) - \left(z_{P_{R21}} s_{P_{R21}} f_{\max} r_2\right)}{\tan\theta_1} \quad (2)$$

$P_{R33}$ 表示 Y 方向上最大负视场（$f_{\min}$）对应的下方光线与 BB 系统中透镜前表面的交点。为防止透镜与反射镜在竖直方向上发生物理干涉，必须保证 $P_{R33}$ 到光轴的竖直方向 Y 距离超过 $P_{R22}$ 到光轴的竖直方向距离。这些数值关系可基于 $L_{R1}$ 的旋转角 $\theta_2$ 与 BS 计算得到。因此，可推导出一系列约束方程（3）：

$$Y_{P_{R33}} = L_{R1} \cdot \sin(2\theta_2) > Y_{P_{R22}}$$

$$\Rightarrow \left(y_{P_{R33}} s_{P_{R33}} f_{\min} r_3\right) > \left(y_{P_{R22}} s_{P_{R22}} f_{\min} r_3\right) \quad (3)$$

为避免 BB 系统中透镜与反射镜在水平方向 Z 上发生物理碰撞，有必要将 $P_{R33}$ 沿水平轴放置在 $P_{R22}$ 的左侧。此外，为保证结构元件安装具有足够空间，这两点之间的水平距离 $Z$ 应超过 $0.5\text{ mm}$。由此得到如下约束方程（4）：

$$Z_{P_{R22}} - Z_{P_{R33}} = \left(z_{P_{R22}} s_{P_{R22}} f_{\min} r_3\right) - \left(z_{P_{R33}} s_{P_{R33}} f_{\min} r_3\right) > 0.5 \quad (4)$$

最终优化后的离焦刺激光路的二维布局图（2D layout）如图 6 所示。

**图 5：** BB 光学系统的物理边界约束点。
**图 6：** 最终优化后的离焦刺激光路的二维布局图。

### 3.2 虚像光路

按照上述设计思路，为实现带有中间像面（intermediate image plane）的大孔径双目 VR-NED 器件，光学系统设计可拆分为两个独立模块。第一个模块包含具有 BB 构型的离焦刺激光路，第二个模块则对应虚像光路（virtual image optical path）。虚像光路是离焦刺激光路沿光轴方向的延伸设计。在透明液晶显示器与高亮度液晶显示器之间的中间部分，整体光路类似于一个 4f 系统（4f system）。在设计阶段，可将其视为由两个相同透镜面对面（face-to-face）放置而构成的 4f 系统。因此，可直接从 CodeV® 光学软件提供的透镜库（lens library）中选择合适的透镜，集成到初始的 1:1 放大率 4f 系统中，随后进行优化与调整以达到设计目标。观察透明液晶显示器与高亮度液晶显示器之间中间部分的光学结构，它与著名的双高斯物镜（double-Gauss objective）极为相似。然而，该系统不具备无限远或远场入射（infinite or far field incidence）的特性，因此不宜直接将双高斯透镜移植到虚像光路中。为解决这一问题，本文采取的策略是对所选双高斯透镜作进一步分解，以双高斯透镜的光阑位置（stop position）作为分割边界，选取双高斯透镜的后半段作为连接元件，随后将其重新构型为具有 4f 系统特征的光路。所选双高斯透镜及其分解过程如图 7 所示，最终优化后的虚像光路二维布局图如图 8 所示。

**图 7：** 所选的双高斯透镜及其分解过程。
**图 8：** 最终优化后的虚像光路的二维布局图。

### 3.3 成像效果评估

鉴于大孔径双目 VR-NED 系统的眼盒（eye box）非常大，水平方向可达 $100\text{ mm}$，而人眼瞳孔直径平均约为 $4\text{ mm}$，因此必须进行精细优化，以确保整个人眼出瞳区域（exit pupil area）都具有最优的成像质量。这一优化需要配置不同的出瞳位置以满足不同需求。将出瞳（exit pupil）设为 $4\text{ mm}$，并对其进行偏心调整（eccentricity adjustment）以实现变焦（zooming）功能，如图 9 所示。图中，蓝色圆圈表示左眼的 $4\text{ mm}$ 出瞳直径，其中心坐标为 $(-32, 0)$；绿色圆圈表示右眼的 $4\text{ mm}$ 出瞳直径，中心坐标为 $(32, 0)$。两圆心之间 $64\text{ mm}$ 的间距表示左右眼之间的瞳距（interocular distance）。利用光学设计软件中的变焦功能，调整出瞳的偏心率（decentering），以模拟人眼在眼盒范围内运动的动态范围。随后对这些不同的变焦组（zoom group）进行系统优化。在优化过程中，对每个变焦设置的成像质量进行分析与评估，以确保不同位置处图像清晰度的一致性。若某个变焦设置的成像质量相较其他设置出现明显下降，则可能需要重新校准权重（weight）以提升其整体性能。[12]

对于离焦刺激光路的左眼位置，图 10(a) 给出了采样空间频率为 $8\text{ lp/mm}$、出瞳为 $4\text{ mm}$ 时的调制传递函数（modulation transfer function, MTF）曲线。这些 MTF 曲线涵盖 25 个视场（field of view），包括中心视场与边缘视场。在 $8\text{ lp/mm}$ 处，MTF 值均高于 0.2。图 10(b) 中的点列图（spot chart）评估结果展示了离焦刺激光路中最终系统的成像质量。在 $100\text{ mm}\times 70\text{ mm}$ 的瞳孔直径下，全视场的平均均方根光斑直径（root-mean-square spot diameter, RMS spot diameter）为 $60.4\text{ μm}$。对于离焦刺激光路的右眼位置，图 11(a) 给出了采样空间频率为 $8\text{ lp/mm}$、出瞳为 $4\text{ mm}$ 时的 MTF 曲线。这些 MTF 曲线涵盖 25 个视场，包括中心视场与边缘视场。在 $8\text{ lp/mm}$ 处，MTF 值均高于 0.2。图 11(b) 中的点列图评估结果展示了离焦刺激光路中最终系统的成像质量；在 $100\text{ mm}\times 70\text{ mm}$ 的瞳孔直径下，全视场的平均 RMS 光斑直径为 $60.4\text{ μm}$。对于虚像光路的左眼位置，图 12(a) 给出了采样空间频率为 $8\text{ lp/mm}$、出瞳为 $4\text{ mm}$ 时的 MTF 曲线。这些 MTF 曲线涵盖 25 个视场，包括中心视场与边缘视场。在 $8\text{ lp/mm}$ 处，MTF 值接近 0.2。图 12(b) 中的点列图评估结果展示了虚像光路中最终系统的成像质量；当瞳孔直径为 $100\text{ mm}\times 70\text{ mm}$ 时，全视场的平均 RMS 光斑直径为 $46.5\text{ μm}$。对于虚像光路的右眼位置，图 13(a) 给出了采样空间频率为 $8\text{ lp/mm}$、出瞳为 $4\text{ mm}$ 时的 MTF 曲线，涵盖 25 个视场（含中心与边缘视场）。在 $8\text{ lp/mm}$ 处，所有 MTF 值均超过 0.2。图 13(b) 给出了虚像光路中最终系统成像质量的点列图评估结果；在 $100\text{ mm}\times 70\text{ mm}$ 的瞳孔直径下，全视场的平均 RMS 光斑直径为 $46.5\text{ μm}$。

图 14(a) 与 (b) 展示了最终系统中各光路的畸变（distortion）评估结果。在 $100\text{ mm}\times 70\text{ mm}$ 的眼盒下，整个视场内的畸变得到有效控制：虚像光路的最大畸变率仅为 $0.32\%$，离焦刺激光路在全视场内仅为 $0.31\%$。当眼盒缩小至 $4\text{ mm}$ 并放置在偏离眼盒中心 $32\text{ mm}$ 处时，虚像光路的最大畸变率为 $0.59\%$（如图 14(c) 所示），离焦刺激光路的最大畸变率为 $0.85\%$（如图 14(d) 所示）。图 15(a) 与 (b) 为最终系统中各光路的垂轴色差（lateral color aberration）。全视场内的垂轴色差得到有效控制：虚像光路全视场的最大垂轴色差为 $22.5\text{ μm}$，离焦刺激光路仅为 $3\text{ μm}$。值得注意的是，两条光路的垂轴色差均保持在单个像素尺寸（$63\text{ μm}$）之内。

**图 9：** $4\text{ mm}$ 出瞳的偏心变焦（decenter zoom）。
**图 10：** 离焦刺激光路最终系统的光学性能分析：（a）在 $8\text{ lp/mm}$ 处所有视场的 MTF 值均高于 0.2；（b）全瞳的 RMS 光斑直径。
**图 11：** 离焦刺激光路最终系统的光学性能分析：（a）在 $8\text{ lp/mm}$ 处所有视场的 MTF 值均高于 0.2；（b）全瞳的 RMS 光斑直径。
**图 12：** 虚像光路最终系统的光学性能分析：（a）在 $8\text{ lp/mm}$ 处所有视场的 MTF 值接近 0.2；（b）全瞳的 RMS 光斑直径。
**图 13：** 虚像光路最终系统的光学性能分析：（a）在 $8\text{ lp/mm}$ 处所有视场的 MTF 值均高于 0.2；（b）全瞳的 RMS 光斑直径。
**图 14：**（a）在 $100\text{ mm}\times 70\text{ mm}$ 眼盒下离焦刺激光路最终系统的畸变网格；（b）在 $100\text{ mm}\times 70\text{ mm}$ 眼盒下虚像光路最终系统的畸变网格；（c）在 $4\text{ mm}$ 眼盒下虚像光路最终系统的畸变网格；（d）在 $4\text{ mm}$ 眼盒下离焦刺激光路最终系统的畸变网格。
**图 15：**（a）与（b）为最终系统中各光路的垂轴色差。

### 3.4 双焦平面场曲计算

在团队既往的工作中，我们曾对近眼显示（NED）光学构型的场曲（field curvature）计算与优化进行过全面探索。[16] 具有大视场角（field of view, FOV）与大瞳孔（pupil）特征的 NED 系统常表现出场曲。在这种情况下，人眼感知到的虚像与理想平面之间通常存在显著差异。在带有场曲的 NED 光学系统设计中，必须精确确定虚像的位置并评估其成像质量。在观察此类系统时，光传播顺序为从屏幕到人眼，出射光趋于无穷远。采用均匀采样（uniform sampling）方法在屏幕显示范围内生成一个 $n\times n$ 的网格点。每个物点发出的光经人眼会聚形成一个弥散斑（spot）。[19] 最优焦平面（optimal focal plane）被识别为弥散斑 RMS 直径最小的位置。

虚像上对应点到出瞳（exit pupil）的距离记为 $L$，人眼焦距（focal length）记为 $f$，出瞳到视网膜（retina）的距离记为 $L'$。已知 $f$ 与 $L'$，即可利用高斯公式（Gaussian formula）确定 $L$。基于该方法，可获得最佳焦平面上对应不同物点的最清晰虚像。计算流程如图 16 所示的流程图。通过上述方法，分别绘制离焦刺激光路与虚像光路的虚像面成像（场曲）结果，如图 17(a) 与 (b) 所示。

在双焦平面光学系统中，由于光学原理本身，不可避免地会出现两个虚像距离不同的像平面。人眼通过观察对应于不同空间深度的不同像平面，获得两组图像信息。为确保舒适的观看体验，有必要将两组像平面的场曲控制在特定范围内，并尽可能逐点（point-to-point）在空间中对准。因此，第一步是通过计算其中一组焦平面的等效虚像数据（equivalent virtual image data）来统一虚像距离。两组焦平面的投影曲线（projection curve）在图 18 中绘制并比较。图中，红色实线框表示虚像光路的虚像数据投影曲线（$\text{VID} = 3\text{ m}$）；红色虚线框表示虚像光路 $5\text{ m}$ 等效虚像数据的投影曲线；绿色实线框表示离焦刺激光路的虚像数据投影曲线（$\text{VID} = 5\text{ m}$）。经比较，在 $5\text{ m}$ 处，离焦刺激光路与虚像光路的曲线数据集中在 $-4.5\sim -5.5\text{ m}$ 范围内，屈光度差异（diopter variance）不超过 $0.05\text{ D}$。这一差异处于有利于人眼舒适度与功能性的合理范围内。

**图 16：** 虚像面场曲计算流程图。
**图 17：** 离焦刺激光路与虚像光路的虚像面成像（场曲）结果。
**图 18：** 两组焦平面的投影曲线。

---

## 4 透镜阵列背光设计与杂散光抑制评估

### 4.1 透镜阵列背光设计

在本文所述的大孔径双目 VR-NED 中，离焦刺激光路中使用的透明液晶显示器（transparent LCD display）本身不具备背光单元（backlight unit）。因此，图像的照明必须从虚像光路中的高亮度液晶显示器（high-brightness LCD display）的背光模块（backlight module）获取，以保证均匀照明。这一要求对高亮度液晶显示器的亮度提出了更高的标准，需超过 $5000\text{ nit}$。传统的侧入式（edge-lit）液晶背光模块通常仅为 $500\text{–}700\text{ nit}$，已不足以满足这一更高标准。此外，此前对 BB 系统的研究发现，普通液晶背光模块的光发散角（light divergence angle）通常超过 $120^\circ$。该角度会在液晶短边方向引入明显的杂散光（stray light），严重损害用户的实时视觉体验。鉴于上述考虑，本文所述的大孔径双目 VR-NED 需要一种兼具高亮度、高均匀性与小发散角的液晶显示器。因此，传统的侧入式照明（side-lit illumination）方式被直下式背光照明（back-lit direct illumination）所取代。通过对透镜阵列（lens array）与 LED 阵列（LED array）进行策略性对准，阵列中每个子 LED（sub-LED）与子透镜（sub-lens）被同轴放置，构成一个能够发射均匀平行光的子单元（sub-unit），如图 19 所示。每个子单元被细长的遮光材料（light-blocking material）包裹，确保单个子 LED 向整个球面发射的光被限制在与子透镜中心线对齐的特定立体角（solid angle）内。同时，任何多余的光被遮光材料吸收或阻挡，从而使子单元发出平行光。多个子单元组装（assembled）在同一平面内，共同覆盖液晶显示器的指定区域，实现平行光输出配置。合理尺寸的衍射元件（diffractive element）被放置在透镜阵列前方，以实现平行光的发散。此处采用菲涅尔表面（Fresnel surface，原文作 Finnier surface）有效降低背光模块的光发散角。经过对杂散光的细致分析，发散角最终确定为 $\pm 30^\circ$。图 20 展示了完整的背光模块及其沿液晶短边方向截面投影的光传播情况。

**图 19：** 阵列中每个子 LED 与子透镜被同轴放置，构成能够发射均匀平行光的子单元。
**图 20：** 完整的背光模块及其光传播。

### 4.2 杂散光抑制

本文对大孔径双目 VR-NED 中的杂散光（stray light）进行了详细研究。为提高仿真结果的真实感，在商业光学软件 LightTools® 中建立了光机结构模型（optomechanical structure model）。光源的角分布（angular distribution）设置为朗伯型（Lambertian），发散角（divergence angle）针对背光优化而调整，设定为 $60^\circ$。[17] 在开始仿真前，需要为各光学表面配置相应的光学属性（optical property），如图 21 所示。

对于本文所述的 VR-NED 系统，虚像光路（virtual image optical path）的理想光线路径（ideal ray path）及相应成像场景的示意图如图 22(a) 所示。从高亮度液晶显示器发出的光经过 M2 与 M1 的光学表面，从 S1 出射。随后，光线被一个理想透镜（ideal lens）会聚，并在接收器（receiver）上形成图像。理想光线路径可表示为：LCD-S17 至 S6-Transparent LCD S5-S4-S2-S3-S2-S1-EPD（理想透镜）-receiver。类似地，离焦刺激光路（defocusing stimulation optical path）的理想光线路径及相应成像场景如图 22(b) 所示。从透明液晶显示器发出的光经过 M1 的光学表面，从 S1 出射。随后光线被理想透镜会聚，在接收器上形成图像。理想光线路径可表示为：Transparent LCD-S5-S4-S2-S3-S2-S1-EPD（理想透镜）-receiver。

在双焦距系统中，离焦刺激光路与虚像光路共享相同的视场角，因此两个焦平面在视觉上具有相同的图像放大率（image magnification）。为区分两个焦平面所提供的图像内容，在 LightTools® 中将离焦刺激光路中的图像旋转 $90^\circ$。所得仿真图像如图 22(c) 所示。为提高仿真结果的保真度并反映空间复用双焦距抬头显示（spatial multiplexing dual focus HUD）的真实使用场景，对两个光源模型（light source model）的辐射功率（radiant power）进行了调整：虚像光路的辐射功率设为 $100\%$，离焦刺激光路的辐射功率设为 $10\%$。[17]

**图 21：** 各光学表面对应的表面编号。
**图 22：** 在降低液晶发散角后抑制显著杂散光的仿真图像：（a）虚像光路的成像情况；（b）离焦刺激光路的成像情况；（c）两个焦平面叠加后的仿真图像。

---

## 5 实验结果

为验证大孔径双目 VR-NED 中虚像光路与离焦刺激光路的显示效果，进行了一项简单测试。采用一台商用相机（commercial camera）模拟人眼，捕获经系统透射后的投影图像。相机放置在光学模块前方，其光阑孔径（stop aperture）与光轴（optical axis）分别与光学装置的瞳孔（pupil）与观察轴（observation axis）对准。图 23(a) 所示的图像分辨率测试图样（image resolution test pattern）被显示在虚像光路中的液晶显示器上。由于透明液晶显示器价格昂贵且易损坏，此处采用一块印有半透明 "DE" 字样的薄膜贴在玻璃板上作为离焦刺激图像，如图 23(b) 所示。如图 24 所示，实验在暗室（dark room）中进行。由于系统具有较大的场曲（field curvature），当分布在三维空间中的虚像被相机捕获为二维图像时，场曲表现为图像的明显变形，这不同于光学系统的畸变（distortion）。但两条光路中图像的清晰度表明该光学模块具有令人满意的成像性能。

**图 23：**（a）虚像光路的图像分辨率测试图样；（b）半透明 "DE" 图案模板。
**图 24：** 暗室中的实验结果。

---

## 6 结论

本文提出一种大孔径、高光学效率（high optical efficiency）的双目 VR-NED 光学系统，实现了 $30^\circ$ 的对角视场角、$100\text{ mm}\times 70\text{ mm}$ 的眼盒以及 $225\text{ mm}$ 的出瞳距离。该系统以鸟浴（BB）光学方案为基础，结合透明液晶显示器件，实现多焦平面显示（multi-focal plane display）。系统中有多个光学透镜参与成像，透镜阵列背光系统（lens array backlight system）提升了两个不同焦平面的光学效率。这使得光学系统能够在保证良好图像亮度的同时实现双焦平面显示。这一光学方案具备视觉训练（vision training）等功能潜力，可进一步拓展其在眼睛健康护理（eye health care）领域的应用前景。

文章重点描述了光学系统的设计与优化方法以及相关约束条件。通过将详细的设计说明与杂散光分析相结合，不断调整以优化光学系统，并对最终系统的整体光学性能给出了客观评估。这种大孔径、高光学效率、双焦平面的双目 VR-NED 系统，可能成为视觉光学（visual optics）领域中用于虚拟现实显示的一种有竞争力的解决方案。与传统的多焦距光学方案相比，本文的光学系统不再采用分束（beam-split）方法，而是将两块液晶显示器在空间中共轴放置以实现空间复用。同时，两块液晶显示器由同一个背光模块照明。这一方法提高了透明液晶显示器在空间中放置的灵活性，并降低了透明液晶显示器的显示亮度，从而增强该光路的离焦刺激效果。采用双焦平面设计需要容纳离焦刺激光路所用显示器的位置，并引入后组透镜（rear lens group）。后者会导致模块结构的总体体积和长度增加。因此，这一增大的空间需求对用户姿势（posture）造成一定限制。尽管该 VR-NED 系统的显示效果令人满意，但与当前常见的大孔径双目 VR-NED 系统相比，光学模块的整体尺寸仍相对较大。未来的设计迭代应优先在实现双焦平面显示的同时，追求更紧凑、更精细的系统布局。

---

## 作者贡献声明（CRediT authorship contribution statement）

**He Wang：** 撰写——审阅与编辑、撰写——初稿、验证（Validation）。**Dewen Cheng：** 方法论（Methodology）、经费获取（Funding acquisition）。**Da Wang：** 经费获取、概念化（Conceptualization）。**Ximeng Wang：** 调查研究（Investigation）。**Yongtian Wang：** 形式分析（Formal analysis）。

## 利益冲突声明（Declaration of competing interest）

作者声明以下可能被视为潜在利益冲突的财务利益/个人关系：作者声明不存在已知的可能影响本文所报道研究的竞争性财务利益或个人关系。本工作由国家重点研发计划（National Key Research and Development Program of China，2021YFB2802100）资助。如有其他作者，其亦声明不存在可能影响本文所报道研究的竞争性财务利益或个人关系。

## 致谢（Acknowledgements）

本工作由国家重点研发计划（2021YFB2802100）资助。

## 数据可用性（Data availability）

本文所述研究未使用任何数据。

## 参考文献（References）

[1] Cheng D, Wang Q, Liu Y, et al. Design and manufacture AR head-mounted displays: a review and outlook[J]. Light: Adv Manuf 2021;2(3):350–69.
[2] Hua H, Javidi B. Augmented reality: easy on the eyes[J]. Opt Photonics News 2015;26(2):26–33.
[3] Cheng D, Duan J, Chen H, et al. Freeform OST-HMD system with large exit pupil diameter and vision correction capability[J]. Photonics Res 2022;10(1):21–32.
[4] Xiong J, Hsiang E, He Z, et al. Augmented reality and virtual reality displays: emerging technologies and future perspectives[J]. Light: Sci Appl 2021;10(1):216.
[5] Carmigniani J, Furht B, Anisetti M, et al. Augmented reality technologies, systems and applications[J]. Multimed Tools Appl 2011;51:341–77.
[6] Sisodia A, Riser A, Bayer M, et al. Advanced helmet mounted display (AHMD) for simulator applications[C]. SPIE, 2006.
[7] Kiyokawa K, Billinghurst M, Campbell B, et al. An occlusion capable optical see through head mount display for supporting co-located collaboration[C]. IEEE/ACM ISMAR, 2003.
[8] Yamazaki S, Inoguchi K, Saito Y, et al. Thin wide-field-of-view HMD with free form-surface prism and applications[J]. Trans Virtual Reality Soc Japan 1999;4(1):453–62.
[9] Cheng D, Wang Y, Hua H, et al. Design of an optical see-through head-mounted display with a low f-number and large field of view using a freeform prism[J]. Appl Opt 2009;48(14):2655–68.
[10] Chen C, Cui Y, Ye Y, et al. Wide-field-of-view near-eye display with dual-channel waveguide[J]. Photonics 2021;8(12).
[11] Nikolov D, Bauer A, Cheng F, et al. Metaform optics: bridging nanophotonics and freeform optics[J]. Sci Adv 2021;7(18):e5112.
[12] Zhao Z, Cheng D, Yang T, et al. Design and evaluation of a biocular system[J]. Appl Opt 2019;58(28):7851–7.
[13] Lambooij M, IJsselsteijn W, Fortuin M, et al. Visual discomfort and visual fatigue of stereoscopic displays: a review[J]. J Imaging Sci Technol 2009;53(3):30201.
[14] Emoto M, Niida T, Okano F. Repeated vergence adaptation causes the decline of visual functions in watching stereoscopic television[J]. J Display Technol 2005;1(2):328–40.
[15] Inoue T, Ohzu H. Accommodative responses to stereoscopic three-dimensional display[J]. Appl Opt 1997;36(19):4509–15.
[16] Li Y, Cheng D, Huang Y, et al. Design and fabrication of a compact coaxial catadioptric augmented reality near-eye display enabled by genetic algorithm[J]. Opt Lasers Eng 2024;176:108112.
[17] Cheng D, Wang H, Yao C, et al. Development of a compact optical see-through head-mounted display with dual focal planes and spatial multiplexing using freeform prisms[J]. IEEE J Sel Topics Quantum Electron 2024;30(2):0100210.
[18] United Technologies Corporation. Helmet mounted display having dual interchangeable optical eyepieces[P]. US 1990;4969714.
[19] Wang D, Cheng D, Yao C, et al. Field curvature analysis and optimization method for near-eye display systems[J]. Displays 2024;84:102777.

---

**Optics and Lasers in Engineering, Vol. 192, Article 108980, 2025.**
:::
