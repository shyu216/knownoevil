---
title: "Birdbath architecture for augmented reality (AR) system - part 1: System setup, optimization, and human vision simulation / part 2: Accurate polarizing element simulation"
icon: note-sticky
---

::: details Chinese Translation
# 增强现实（AR）系统的鸟浴（Birdbath）架构——第 1 部分：系统搭建、优化与人眼视觉仿真 / 第 2 部分：精确的偏振元件仿真

**作者：** Ryosuke Niitsu, Yuan Chen（第 1 部分）；Yuan Chen, Chih-Hao Chen（第 2 部分）

**原文：** Synopsys / Ansys Optics Knowledgebase

- 第 1 部分：[Birdbath architecture for augmented reality (AR) system - part 1: System setup, optimization, and human vision simulation](https://optics.synopsys.com/hc/en-us/articles/42661797483155-Birdbath-architecture-for-augmented-reality-AR-system-part-1-System-setup-optimization-and-human-vision-simulation)
- 第 2 部分：[Birdbath architecture for augmented reality (AR) system - part 2: Accurate polarizing element simulation](https://optics.synopsys.com/hc/en-us/articles/42661805117971-Birdbath-architecture-for-augmented-reality-AR-system-part-2-Accurate-polarizing-element-simulation)（最后修改：2025-01-21）

**涉及软件：** Zemax OpticStudio（序列模式 / 非序列模式）、Ansys Speos、Lumerical STACK

---

## 第 1 部分：系统搭建、优化与人眼视觉仿真

### Step 1：透镜设计（OpticStudio / Lens Design）

透镜设计在 Zemax 序列模式（sequential mode）下完成。

系统出于工程师的习惯采用**逆向设计**（designed reversely）。在真实物理系统中，光源是微显示器（micro display），像面则是人眼视网膜（retina）（出瞳/入瞳（exit/entrance pupils）与人眼重合）。需要记住：对于人眼感知（human perception）而言，畸变（distortion）和横向色差（lateral color）会**反向**（inversed）。

#### 1.1 系统搭建（System Setup）

搭建流程：先设置系统孔径（system Aperture）而不设视场（fields）→ 添加透镜元件（Lens elements）→ 设置视场角（Field of View）。这样做可以在建模的任意阶段检查布局（layout），而不会出现潜在的全反射（TIR, total internal reflection）问题。

本例中的孔径——更确切地说是眼盒（eye box）——设为 $8\text{ mm}$。孔径类型（aperture type）设为 **Float By Stop Size**，以便后续模拟不同的人眼位置。

出瞳距离（eye relief）的定义可能因人而异：可以是眼盒与眼镜机械部件之间的距离，也可以是眼盒与倾斜平板光学中心之间的距离。这里采用后者，设为 $15\text{ mm}$。

接着添加一块 BK7 材质、厚度 $0.5\text{ mm}$ 的平板（plate）。

使用 **Tilt/Decenter Elements**（倾斜/偏心元件）工具将平板旋转到所需角度，本例中绕 X 轴倾斜 $-40^\circ$。

随后将反射镜（mirror）置于倾斜平板右侧，并将材料设为 mirror。反射镜表面厚度（thickness）取倾斜平板与反射镜之间距离的**相反数**，使光线在反射镜的**后表面**（rear surface）反射。

后表面也可以用 **Add Fold Mirror** 工具方便地建模。

由于系统已经被两次折转（mirrored twice），为了继续光线传播，此时厚度须设为**正值**。作为起始点，距离可以任意给定。

在设置视场之前，先快速查看当前系统，确认搭建是否正确。

设置视场没有标准流程：既可以直接按角度（angle）设置，也可以按显示器尺寸（display size）设置。**Fields Wizard**（视场向导）可方便地生成网格视场（grid field）。

也许你会怀疑：在旋转对称系统（rotational symmetric system）中设置矩形视场（rectangular field）是否合理。从成像质量（image quality）角度看，径向视场（radial field）与矩形视场并无区别，但平板和曲面反射镜的尺寸会完全不同。

这里将**近轴视场高度**（paraxial field height）设为视场类型（field type），并可在优化中期使用视场类型转换工具（field type conversion tool）将其转换为角度。

#### 1.2 优化（Optimization）

评价函数（merit function）的构建目标是满足规格要求并保证可制造性（manufacturability）。

视场角（field of view）作为最重要的参数之一，可通过入瞳处的光线入射角（RAID）或系统有效焦距（EFFL, effective focal length）来控制。一旦视场角接近目标，即可将视场类型设为角度，转而控制视场尺寸与畸变（或有效焦距）。

根据要控制的畸变类型，可使用 DISG、DIMX 或实际像高 REAX/REAY 来校正畸变。当系统含有非球面（aspherical surfaces），尤其是元件靠近像面时须格外小心：建议增加多个视场（某些情况下还需多个光瞳位置（pupil positions）的光线），以避免视场中间位置出现高畸变而未被发现。若只校正了边缘位置的畸变，仍会看到电视畸变（TV distortion）。如果增加了多个视场，其权重（weight）与目标值（target）须仔细选择，使各视场在优化中具有等效的影响。

横向色差（lateral color）可用 LACL 或 REAX/Y/R 控制；轴向色差（axial color）可用 AXCL 计算，或用 REAY+RETY（另外两个方向同理）组合计算偏移量（shift）。

提升成像质量的方法很多，最高效的是用优化向导（optimization wizard）生成。值得尝试**对比度优化**（contrast optimization），它可以加速 MTF 优化。涉及 MTF 计算时，须注意 OpticStudio 中**子午（tangential）与弧矢（sagittal）方向**的定义方式，参见相关 KBA：*Understanding tangential/sagittal in OpticStudio and how to rotate rays*。

可制造性方面，需要同时考虑元件和机械结构。

对于元件，重要的是把厚度约束在合理范围。可以使用优化向导中定义的约束，但必须记住它并非对所有条件都有效。对于非球面透镜，可用 FTLT 和 FTGT 限制最小/最大厚度；某些情况下需要控制直径与厚度之比（ratio of diameter against thickness），可用 DMVA 和 FTLT 实现。若将目标设为 0，它会读取当前值作为最小值——这一技巧可用于许多边界操作数（boundary operands）。圆锥常数（conic constant）也应限制在一定范围内以避免制造问题，可用 COVA+ABLT 实现。

两个元件之间的距离不能为负，这也可以用 FTGT 控制。

鸟浴（Birdbath）设计中还需考虑更多约束。

为了减小厚度，倾斜平板与曲面反射镜之间的距离应尽可能小，这可以通过 RAGZ 控制角光线（corner ray）的传播来实现。

另一个重要问题是光线不能与透镜元件相交（coincide）。极端情况是角落处低视场的光线，此时曲面最靠近反射光线，可按相关 KBA 的方法控制：*Modelling a holographic waveguide for Augmented Reality (AR) systems: part 2*。

光线与透镜元件相交的另一种情形如下图所示。

目前尚无完全控制倾斜元件与光线之间距离的方法。

一种稳妥的方法是将 RAGY 的透镜顶点（lens vertex）设为大于曲面反射镜反射（或入射）的上边缘光线（upper ray）。另一种方法是确保曲面位于上边缘光线之上。非球面透镜会被裁剪（cut）以减小尺寸；可以采样一组曲面坐标数据，并与极端条件下的光线比较。**ZPLM** 可让评价函数保持简洁（参见 *Optimization using a ZPL Macro: the ZPLM operand*）。最后一种方案是设定合理的距离范围，使上方眼位（upper eye position）处的系统略有渐晕（slightly vignetted），以获得更好的光学性能。

### Step 2：人眼感知（Speos / Human Perception）

机械设计完成后，可以利用 Speos 的人眼视觉仿真（human vision simulation）。以下是在人眼视觉模式（human vision mode）下，眼镜底部有/无遮光罩（light shield）时的 Speos 仿真结果对比。

#### 2.1 导入 Step 文件（Import the Step file）

`.step` 文件可通过 **Assembly → File** 导入。

#### 2.2 创建材料与局部网格化（Create materials and Local Meshing）

光学材料（optical materials）通过 **Light Simulation → Material → New Material → Volume & Surface Properties** 创建。色散系数（constringence）等同于 Zemax OpticStudio 中的阿贝数（Abbe number）。对于工作中的透镜，将表面设为 **Optical Polished**（光学抛光）很重要。

材料创建后会显示在 Definition 窗口中，与 Sources（光源）、Sensors（传感器）、Simulations（仿真）并列。

若要修改输入设置，可在 Simulation 面板中双击某个条目，在 Definition 选项卡中设置该仿真单元的细节。

对于半反射平板（half reflective plate），应将其定义在**简单散射表面**（simple scattering surface）中。

目前将机械部件设为完全吸收（totally absorptive）。仿真中使用的所有部件都必须指定材料；这里使用 0% 反射率的 mirror 设置，意味着光线打到该机械部件时会被吸收。如需杂散光（stray light）分析，可改用 BRDF（bidirectional reflectance distribution function，双向反射分布函数）。

所选物体会显示在右下方名为 Geometry 的栏中；此处显示的内容将被赋予该材料的特性。

需要牢记：SPEOS 会把所有物体转换为**网格**（meshes）。网格越细，精度越高，但仿真时间越长。为在精度与效率之间取得平衡，光学部件可能需要更细的网格，可通过 **Local Meshing**（局部网格化）修改。

#### 2.3 将材料与局部网格化应用到物体（Apply materials and Local Meshing to objects）

要将材料应用到某个物体，可点击该材料，再点击橙色按钮选择物体并将材料施加其上。对于多个使用相同材料的物体，可按住 Ctrl 并点击多选。

与材料设置类似，局部网格化设置也用同样的操作方式施加。

#### 2.4 准备显示光源与环境（Prepare display source and environment）

物体设置好合适的材料与表面特性后，可为系统添加光源（light source）以模拟显示面板（display panel）。例如选择 **Light Simulation → Display** 并配置显示信息。

环境（environment）略有不同：它是曲面（curved），可通过 **Light Simulation → Ambient → Environment** 生成。

可根据要建模的场景添加多个光源，更多信息见 *Creating a Display Source*。

#### 2.5 设置人眼视觉探测器（Set human vision detector）

人眼视觉探测器（human vision detector）可通过 **Light Simulation → Human Eye** 创建。

#### 2.6 配置仿真并运行（Configure the simulation and run）

所有单元设置完成后，即可创建仿真（simulation）并选择所需的物体、光源和探测器来仿真该鸟浴架构；本例使用**逆向**（inverse）仿真。

仿真可通过右键点击仿真 → compute，或点击布局窗口中的仿真按钮来运行。

Speos 支持人眼视觉仿真，能够反映 OpticStudio 的设计数据以及随后设计的机械部件。

本例中的仿真是在理想条件下进行的，包括材料设置。若要使仿真更接近真实环境，还需要更多参数。

---

## 第 2 部分：精确的偏振元件仿真

### 引言（Introduction）

如前一篇文章所述，让该鸟浴架构实现透视（see-through）有两种不同方式：一种是使用半反射镀膜（semi-reflective coating），另一种是利用**偏振元件**（polarizing elements）。引入偏振元件是为了提高光效率（light efficiency）并改善漏光（light leakage）表现。

在非序列模式（non-sequential mode）下，偏振元件有三种建模方式：**Jones Matrix Object**（琼斯矩阵物体）、**DLL: Jones Matrix NSC**，以及 **JSON 文件**（sub_wavelength model，亚波长模型）。

Zemax NSC 模式下的 Jones matrix object 有一些缺点：

1. 仅在传播方向垂直于物体（normal to the object）时有效；
2. 无法针对不同波长和入射角定义多个琼斯矩阵（Jones matrices）。

DLL (Diffractive): Jones Matrix NSC 能正确处理斜入射（oblique incidence），包括反射模式（reflection mode），但无法针对多波长和入射角定义。

对某些用户而言，他们可能只有各偏振态的测量结果，而没有定义偏振所需的真实材料参数。因此，能够随波长和入射角变化的琼斯矩阵变得至关重要。JSON 文件针对多个入射角和波长包含 (output S, output P, input S, input P) 分量，其概念与琼斯矩阵相同。

总之，使用 **Lumerical sub_wavelength model** 的优势在于：

1. 支持各向异性建模（anisotropic modeling）；
2. 可存储多个入射角和波长的数据；
3. 可同时建模反射、透射（以及衍射）；
4. 在曲面（curved surfaces）上正确表现偏振行为；
5. 相比双折射光线追迹（birefringent ray tracing）快得多。

本部分将建立含偏振元件的模型：先用 Lumerical 构建四分之一波片（QWP, quarter waveplate）模型并用 STACK 仿真，再用 Zemax OpticStudio 通过 Lumerical 导出的 Json 文件仿真偏振行为。

### Step 1：QWP 仿真（Lumerical）

#### 1.1 QWP 规格（Specification of QWP）

相位差（phase difference）是入射角和波长的函数。评估 QWP 设计时，波长与工作角度范围都须考虑。

波长及其权重（weights）根据显示器特性选取，本例选用 $486\text{ nm}$、$588\text{ nm}$、$656\text{ nm}$。

工作角度（working angle）可用 MXAI 评价函数操作数（merit function operand）计算。该边界操作数（boundary operand）从定义的视场追迹边缘光线（marginal rays）和主光线（chief rays），并报告在所定义 Surf 表面上的最大角度。不同透镜设计该值可能不同，设置规格时请谨慎。

#### 1.2 QWP 设计（QWP design）

该知识库文章详细解释了如何设计此类波片：*How to model and design real waveplate in OpticStudio*。对不太熟悉 OpticStudio 偏振设置的工程师，这是一份很好的参考资料。

消色差波片（achromatic waveplate）设计在正入射（normal incidence）时性能更好，但在大入射角下无法给出令人满意的结果。可通过在偏振光瞳图（Polarization pupil map）中加入极限视场角（extreme field angle）来快速检查性能。

该 QWP 的最终参数为：

| 材料（Material） | 厚度（Thickness, um） | Ne@588nm | No@588nm |
| --- | --- | --- | --- |
| 石英（Quartz） | 15.865 | 1.5443 | 1.5534 |

#### 1.3 QWP 仿真（QWP simulation）

Lumerical STACK 的信息见 *STACK Product Reference Manual*。

`stackrt` 是生成所需结果的合适脚本命令：它用解析传输矩阵法（analytic transfer matrix method）计算平面波（plane wave）通过多层堆叠（multi-layer stack）的反射与透射，返回 S 和 P 偏振的透射/反射功率比例（$T_s, T_p, R_s, R_p$）以及复反射/透射系数（complex reflection and transmission coefficients）$t_s, t_p, r_s, r_p$。

仿真 QWP 所用代码类似于此处生成的代码：*Antireflective circular polarizers in OLED display*。

##### 1.3.1 系统定义（System Definition）

`stackrt` 仿真可在给定折射率、厚度、入射角 $\theta$ 下进行。它始终假设入射面（plane of incidence）为 xz 平面（$\phi = 0$）。

为获得各向异性层（anisotropic layers）对某一极角（polar angle）$\phi$ 入射光的响应，需要将相应材料的光轴（optic axis，也即介电常数张量（permittivity tensor））旋转 $-\phi$。

为获得多频率、多入射角的结果，建议在脚本开头设置采样（sampling），以便日后轻松调整。

STACK 中的系统由 air–Quartz–air 构成：

- 频率选取为 f、d、c 线；注意单位用**米**（meter）而非 OpticStudio 中的 mm；
- 空气层厚度可设为 0；QWP 使用优化后的元件厚度；
- 如前所述，QWP 的最大入射角为 $15.2^\circ$，这里取 $16^\circ$ 作为最大角；
- 至于 $\phi$，光线可能从某一极角入射，因此需覆盖 $0$ 到 $360$ 的范围。

##### 1.3.2 材料数据（Material Data）

这里定义每层的折射率（refractive index）。在直接输入折射率之前，可先检查材料数据库中是否已有该材料；若有，可用 `getfdtdindex` 脚本命令直接读取（见 *getfdtdindex - Script command*）。

目前数据库中没有 Quartz 的数据，必须自行输入。该模型简化为**非色散**（non-dispersive）。折射率信息可在 Material Catalog 中查到。

寻常光折射率（ordinary refractive index）为 $1.5443$，非常规光折射率（extra-ordinary refractive index）为 $1.5534$。

由此生成材料索引（material index）与介电常数矩阵（permittivity matrix）。

##### 1.3.3 所有频率与角度的仿真（Simulation for all frequencies and angles）

由于内置 `stackrt` 无法考虑极角 $\phi$，对于不在 XZ 平面内的光线，我们必须旋转介电常数矩阵。假设旋转矩阵为 $R$，则新的介电常数矩阵为：

$$\varepsilon' = R\,\varepsilon\,R^{-1} = R\,\varepsilon\,R^{T}$$

（其中 $R$ 为正交旋转矩阵，$R^{-1} = R^{T}$。）

在脚本 `used_function.lsf` 中，它被写成计算旋转后介电常数矩阵的函数。为便于阅读，部分代码被隐藏。该函数设计为兼容色散材料（dispersive materials），使用的角度为**欧拉角**（Euler angles）。

接下来是脚本中最重要的函数：为所有频率、在指定入射角下生成结果，并创建矩阵存储仿真结果。

最后运行仿真，得到给定 $\phi$ 下入射光线的结果。请记住：光线被假定在 XZ 平面内，因此在 X 方向进行仿真的欧拉角为 $(\text{angle} - \phi)$。

某些情况下系数必须归一化（normalized），更多信息见 *Metamaterial S parameter extraction*。

p 偏振光（p-polarized light）的反射可能来自 $r_{pp}$ 和 $r_{sp}$ 的反射；s 偏振光（s-polarized light）同理。

数据被重新整理以导出为 `.Json`。

重要的是把角度设为**相反数**（opposite），因为 QWP 将用于镜像空间（mirror space）：光线从反射镜返回并二次穿过 QWP。

最后，所有数据存入 `.Json` 文件并导入 Zemax OpticStudio。

### Step 1（替代方案）：用实测数据生成 QWP（Lumerical）

另一种方法是使用操作数 **CODA**，其 data 110 是 Ex 与 Ey 之间的相位差（phase difference）。这里使用来自无穷远、具有不同视场角的光线。期望相位差为

$$-1.5707\times[1;\ 0.99;\ 0.97;\ 0.94;\ 0.9]$$

结果如下图所示。

在序列模式下用自定义表面（user defined surface）读取 LSWM 是一项尚未充分测试的隐藏功能。若想尝试该 dll，请提交 support ticket，以便我们分享 dll，并为该功能请求投票，使其尽快发布。

### Step 2：仿真（OpticStudio）

透镜设计流程在第 1 部分中已说明。

通过使用 **Convert to NSC group**（转换为非序列组）并做少量修改，即可快速检查含偏振元件系统的性能。由于系统中有导入的 `.Json` 文件，可以先用一个测试系统（test system）检查功能是否正常。对不熟悉偏振设置的用户，该系统可以帮助快速理解其在非序列模式下的工作原理。

#### 2.1 测试系统（Test System）

如上所述，有几个关键的偏振元件需要考虑：**吸收式偏振片**（absorptive polarizer）用于消除从眼镜底部进入人眼的光线。可生成来自显示器的多条光线，以检查不同入射角下的性能。

先追迹第一条偏振光线。推荐使用 **Source Ray** 物体快速检查给定方向下的性能。这里设 $J_x = 1$、其余为 0，以模拟线偏振光（linear polarized light）。偏振选项卡（polarization tab）中定义的参考轴（reference axis）可能导致不同的初始偏振状态；设置前建议阅读帮助文件：*Defining the Initial Polarization*。要理解偏振建模，可参考 *Review of Polarization Concepts » Definition of Polarization Terms*。本例中应选择 **Y 轴参考**，使 Ey 被消除（eliminated）。该论坛帖中的图很直观：*Visualize the polarization direction for different references*。

更多信息请参阅 *Lumerical Sub-wavelength Model: Usage in Zemax OpticStudio*。

最后，我们要在倾斜平板的前表面建模**线偏振片**（linear polarizer），使来自底部的光线不会被反射到人眼。该线偏振片用于消除 Ex，这里使用 **Jones Matrix dll**。更多信息见 *DLL (Diffractive): Jones Matrix NSC*。注意：若折射率不为 1，该 dll 无法正确工作。

光被建模为**非偏振光**（unpolarized）。

#### 2.2 真实系统（Real System）

序列模式下设计的系统可用内置工具 **Convert to NSC Group** 转换为非序列模式，再加少量修改以建模偏振元件。

1. 显示器（display）用带 `Lambertian_Overfill.DLL` 的 **Source DLL** 物体建模。这样仿真更高效，因为只发射能打到透镜的光线。
2. **Slide** 物体可用位图（bitmap）作为掩膜（mask）；其位置应相对源物体略微偏移，从而构建朗伯图像光源（Lambertian image source）。
3. 人眼有两种建模方式：一是在眼盒（eye box）位置放置探测器并查看**角度空间**（Angle Space）数据；二是加一个近轴透镜（paraxial lens），将探测器放在其焦平面上。我们关心的是**位置空间**（Position Space）。本模型采用带近轴透镜的方案。
4. 阻挡不真实的光路（unrealistic light path）很重要：在眼盒位置和场镜（field lens）处加入环形遮挡（annulus）。
5. 倾斜平板更接近矩形而非圆形：使用矩形体（rectangular volume），并在其后表面施加 **PASS_P** 镀膜。
6. 线偏振片建模为 **User Defined Object**，不设置材料。
7. QWP 建模为附着在曲面反射镜上的薄膜（film）。所需形状无法直接用支持衍射面的物体建模，因此需要用**原生布尔运算**（Boolean native）将一个兼容衍射 dll 的物体与另一物体组合，生成所需形状。别忘了对父物体勾选 "Rays Ignore This Object" 和 "Do Not Draw Object"。更多信息见：*How to use the Boolean CAD, Boolean Native and Compound Lens objects, and the Combine Objects tool*。

至此所有设置完成，可以运行分析，用一个简单的 QWP 检查性能。

**上一篇：** Birdbath architecture for augmented reality (AR) system - part 1: System setup, optimization, and human vision simulation
:::

![](./birdbath_zemax.png)

第 0 行 OBJECT：物面（人眼/眼盒侧），距离无穷远。

第 1 行 STOP（光阑/眼盒）：这是系统的孔径光阑，也就是文档里说的眼盒（eye box）。Clear Semi-Dia = 3.250（直径约 6.5 mm，你之前想设 8 mm 的话这里应改为 4）。Thickness = 15.000，对应文档说的出瞳距离（eye relief）15 mm。

第 2 行 Coordinate Break：坐标断点，用来实现倾斜/偏心。这是 Tilt/Decenter 工具插入的，对应文档绕 X 轴倾斜 -40° 的操作（具体角度在面的属性里）。

第 3 行 (aper) Standard，BK7：倾斜平板的前表面，厚度 0.455（文档说 0.5 mm，优化后略有变化）。Clear Semi-Dia = 13.135。

第 4 行 (aper) Standard：倾斜平板的后表面，厚度 -0.455（负值是因为坐标断点后的符号约定），Material 为空（表示空气）。

第 5 行 Coordinate Break：第二个坐标断点，恢复坐标或设置反射镜前的倾角。

第 6 行 Dummy Standard：虚拟面（Comment 标了 Dummy），厚度 10.152，用于控制平板与反射镜之间的距离。文档说这个距离应尽可能小以减小厚度。

第 7 行 (aper) Standard，MIRROR：这是曲面反射镜。Radius = -48.3...（负曲率），Material = MIRROR 表示反射。Thickness = -10.152，负号表示光线反射后往回走。这就是文档里“反射镜表面厚度取平板与反射镜距离的相反数”的体现。

第 8 行 Coordinate Break：反射后的坐标断点。

第 9 行 (aper) Standard，MIRROR：另一个反射镜面（可能是第二个折转镜，或文档里说的“两次折转”中的另一次）。厚度 0.000。

第 10 行 Coordinate Break：再次折转坐标。

第 11 行 Standard：空气面/过渡面，厚度 8.740，通往透镜组。

第 12 行 (aper) Even Asphere，OKP4HT：非球面透镜前表面。Radius = 15.843，厚度 6.734，材料 OKP4HT（光学塑料/玻璃），Conic = -0.640。Clear Semi-Dia = 10.436。

第 13 行 (aper) Even Asphere：非球面透镜后表面。Radius = 1188...（接近平面），厚度 0.458，Conic = -49.467。Clear Semi-Dia = 9.376。

第 14 行 IMAGE：像面（微显示器侧），Clear Semi-Dia = 8.548。

### 什么叫“顺（正向追迹）”，什么叫“逆（逆向追迹）”？

判断顺逆的唯一标准，是看微显示屏（Micro-display）和人眼（Eye）在镜头数据编辑器（LDE）里的位置：
- 顺光路（Forward Ray Tracing）：符合现实物理发光顺序
	- 现实物理世界：微显示屏是发光器件，光子从屏幕像素发出 $\rightarrow$ 穿过透镜组 $\rightarrow$ 射入人眼瞳孔。
	- Zemax 顺向设置：第 $0$ 面 (OBJ) $=$ 微显示屏，中间 $=$ 透镜组，最后一面 (IMA) $=$ 人眼（瞳孔/视网膜）。
- 逆光路（Reverse Ray Tracing）：把光源和接收器倒过来算
	- Zemax 逆向设置（也就是你第二张截图里的结构）：
		- 第 $0$ 面 (OBJ) $=$ 人眼看到的无穷远虚像（厚度 $\text{Infinity}$）
		- 第 $1$ 面 (STOP) $=$ 人眼瞳孔（半口径 $3.25\text{\ mm}$）
		- 第 $14$ 面 (IMA) $=$ 微显示屏
	- 电脑算的是：假设光从人眼瞳孔钻进去，倒着穿过透镜，最后聚在微显示屏上。


### 哪个面是“每种颜色一个点”，哪个面是“混在一起/铺开的”？

因为这是逆光路（物面=无穷远虚像，Stop=人眼瞳孔，像面=微显示屏），光线从第 1 面走到第 14 面的形态变化如下：

① 第 14 面（IMAGE，即微显示屏）：每种颜色聚成一个独立的小点

- 表现：你在第 14 面上会看到 9 个清晰分离的彩色小点（不同颜色各占一个位置）。
- 为什么：
	- 第 14 面是像面（微显示屏）。根据光学成像原理，来自某一个特定方向（某一个视场角，即某一种颜色）的所有平行光线，经过 Birdbath 透镜组聚焦后，必须汇聚在显示屏上的同一个像素点上。
	- 不同视场角（不同颜色）对应屏幕上的不同像素坐标，所以是“每种颜色各成一个点”（注：如果存在垂轴色差，同一个视场下的红绿蓝三色波长才会错开，但你当前设置里勾选了 Wavelength: 2 单波长绘图，所以每个视场就纯粹是一个单色锐点）。

② 第 1 面（STOP，即人眼瞳孔）：所有颜色完全重合，铺满整个圆面

- 表现：在第 1 面（半径 3.250 mm 的圆孔）上，所有颜色的光线完全重叠在一起，均匀铺满整个 6.5 mm 直径的瞳孔。
- 为什么：
	- 第 1 面是系统的孔径光阑（Stop），代表人眼瞳孔/动眼框（Eyebox）。
	- 在正常观看时，显示屏上任何一个像素（任何视场角、任何颜色）发出的光，都必须充满整个人眼瞳孔，人眼才能在瞳孔范围内的任意位置看到完整画面。因此在 Stop 面上，所有视场的光束是共孔径重合的。

③ 中间光学面（第 3~13 面，如凹面镜 7、分光镜 9、中继透镜 12~13）：彩色光束部分交叠、逐步收拢

- 表现：在凹面反射镜（Surface 7）和分光镜（Surface 9）上，不同颜色的光束呈现出既相互交叠、又有一定空间错位的圆形/椭圆形光斑。
- 为什么：
	- 这些面既不在光阑（Stop）上，也不在焦平面（Image）上，而是处于光束从“完全重合（瞳孔）”向“完全分离（显示屏）”过渡的中间位置。
	- 越靠近第 1 面，不同颜色的光斑重合度越高；越靠近第 12~13 面（塑料非球面透镜 OKP4HT），不同颜色的光斑就越往各自对应的屏幕像素方向分开。