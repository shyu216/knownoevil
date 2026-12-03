---
title: "Glasses-free 3D display with ultrawide viewing range using deep learning"
icon: note-sticky
---

::: details Chinese Translation
# 基于深度学习的超宽观看范围裸眼3D显示

**Glasses-free 3D display with ultrawide viewing range using deep learning**

Weijie Ma¹,²,³, Zhangrui Zhao²,⁴, Canyu Zhao⁵, Wanli Ouyang²,⁶ ✉ & Han-Sen Zhong²,³ ✉

¹复旦大学计算机科学与人工智能学院，上海，中国。²上海人工智能实验室，上海，中国。³上海创新研究院，上海，中国。⁴北京航空航天大学计算机科学与工程学院，北京，中国。⁵浙江大学计算机科学与技术学院，杭州，中国。⁶香港中文大学信息工程系，香港特别行政区，中国。✉电子邮件：wlouyang@ie.cuhk.edu.hk; zhonghansen@pjlab.org.cn

*Nature* | 第648卷 | 2025年12月4日 | 第76–83页

## 摘要

裸眼三维（three-dimensional, 3D）显示器为用户提供沉浸式视觉体验，无需任何可穿戴设备¹,²。要实现高质量3D成像，显示器需要同时具备大的线性尺寸和宽观看角度。然而，光学系统的空间范围与带宽之间的权衡——即空间带宽积（space–bandwidth product, SBP）——传统上制约了两者的同时最大化。最常见的两种3D显示方法——全息显示（holographic display）³,⁴和自动多视显示（automultiscopic display）¹,⁵,⁶——分别牺牲了尺度或观看角度。近年来，一些人工智能增强的实现展示了缓解这些约束的方向，但它们仍在设定的空间带宽积内运行⁷,⁸。因此，制造大规模广角3D显示器仍然具有挑战性⁹。本文报道了一种大规模全视差（full-parallax）3D显示器的实现，在低成本光场传输装置上实现超过100°的无缝观看范围，帧率保持在50 Hz以上，分辨率为1,920 × 1,080。该设备称为EyeReal，通过精确建模双眼视图并结合深度学习实时优化（deep-learning real-time optimization）实现，能够为每只眼睛生成最优光场输出。我们的设备有望应用于教育工具、3D设计和虚拟现实¹⁰,¹¹。

## 正文

提供无需额外可穿戴设备的三维（3D）感知体验，即裸眼3D或自动立体显示（autostereoscopic display），可以彻底改变人类与数字世界的交互方式¹,²,⁷。这与"终极显示器"（ultimate display）¹¹,¹²的愿景一致——在自然范围内以宽观看角度和大成像尺寸再现光场。实现这一愿景从根本上受限于空间带宽积（SBP），这是一个封装了光学系统中空间分辨率与角度多样性之间内在耦合关系的物理量，最终受拉格朗日不变量（Lagrange invariant）¹³的约束。

自动立体显示技术的发展主要沿两条互补路径推进：一是聚焦于紧凑、可更新全息显示³,⁷,¹⁴⁻¹⁸，二是具有预设视图的自动多视架构¹,⁵,⁶,¹⁹⁻²⁴。前者能够实现精确的光场控制，但仍局限于厘米级显示器（图1a）。相反，自动多视显示器可扩展至桌面尺寸，但牺牲了预设视图之外的连续性或适应性（图1b,c）。这些方法，连同数十年来对多种显示技术的探索⁹，在推进最新技术水平的同时，也暴露了被动、有限SBP利用所固有的挑战。近期的努力⁷,⁸,¹⁷,²⁵通过基于深度学习的算法扩展了这些技术，力求缓解架构约束并优化显示效果。然而，这些进展在很大程度上仍停留在现有框架内，并继续依赖于这种静态且部分利用可用SBP的方式。这一内在局限性表现为始终无法同时实现可扩展性和保真度，迫使在显示尺寸、观看角度和视差完整性之间做出权衡。尽管先前的发展推动了该领域的进步，但这些约束凸显了重新思考SBP利用方式和探索理想自动立体显示新模型的必要性。

本文提出EyeReal——据我们所知，这是首个主动式解决方案，能够实时最优地利用有限的SBP，实现桌面显示器尺度的全视差裸眼3D显示，具有无缝超宽观看范围。EyeReal由深度学习引擎驱动，动态利用眼睛周围的SBP（图1d），在保持全息级角度范围的同时，将显示尺寸扩大超过10³倍。视野范围远超100°观看角度，支持全方向无缝成像过渡，并通过能够输出真实光场的原型进行了演示。这源于将物理精确的双眼建模与人工智能（artificial intelligence, AI）相结合的计算方法，实现眼睛周围的实时质量优化，而光场硬件则作为这种有效且连续SBP利用的平台。EyeReal提供全视差3D体验，即立体视差（stereo parallax）、运动视差（motion parallax）和焦距视差（focal parallax），满足标准自动立体显示器的所有标准²⁶。任意双眼观看的实时光场合成在消费级液晶显示器（liquid-crystal display, LCD）堆叠上以超过50 Hz的帧率和1,920 × 1,080的空间分辨率运行，无需空间光调制器（spatial light modulator, SLM）或透镜阵列等专用光学器件。这一开创性的SBP利用探索，以低成本硬件实现无缝、超宽、大规模3D显示，为下一代显示器奠定了实用基础，并开启了数字娱乐、智慧教育、培训和工业设计等领域的变革性应用¹⁰,¹¹,²⁷。

## 动态SBP利用

我们从真实光场生成的范式转变开始，这作为SBP利用最大化的物理基础，能够随时间在眼睛周围精确聚合最优信息。如傅里叶光学（Fourier optics）所确立的，SBP描述了光学显示系统的信息容量²⁸，其数学表达式为²⁹：

$$S = \frac{A}{\delta_x \delta_y} = 4A u_{x,max} u_{y,max} \quad (1)$$

其中 $A$ 表示面积，$\delta_x$ 和 $\delta_y$ 是像素尺寸，$u_{x,max}$ 和 $u_{y,max}$ 是根据奈奎斯特采样定理（Nyquist sampling theorem）沿x轴和y轴的带宽极限。对于分辨率为 $N_x \times N_y$、面积为 $L_x \times L_y$ 的系统，这简化为 $S = N_x N_y$。考虑一维情况，对于最大带宽为 $u_{max}$、波长为 $\lambda$ 的光场，视场角（field of view, FOV）由下式给出³⁰：

$$FOV_{1D} = 2\arcsin(\lambda u_{max}) \quad (2)$$

高分辨率成像意味着高空间频率²⁸，导致光学信息通量的横截面积很小，进而导致3D显示器的观看角度狭窄。例如，一台24英寸1,920 × 1,080显示器具有210万SBP，在532 nm绿光波长下产生的FOV仅为约0.1° × 0.1°。一个仅20 cm × 20 cm的完整光场将需要565G SBP，远远超出当前显示技术的极限，即使采用先进发光二极管（light-emitting diode, LED）封顶的十亿像素分辨率³¹。尽管做出了努力³²,³³，与天文数字般的要求相比，扩大SBP的进展仍然微乎其微，近期研究³⁴,³⁵仍宣称其不足以满足实际应用。

鉴于此，为持续最优利用本质上稀缺的SBP，我们利用人脑对透视切换的响应间隔，实时优化双眼周围的光学信息通量。我们在每个时间戳主动将光场中有限的、最清晰的区域聚合到双眼中心及其邻域。相应地，为使这一策略适应广泛物理范围内的任意观看方向，需要精确构建全空间维度（水平、垂直和径向）上与双眼需求对齐的真实立体视差。关键在于使光学聚合匹配实际视锥场（frustum field，由眼睛或虚拟相机定义的透视观看体积³⁶；示意图见扩展数据图1），而非依赖现代光场显示器中通常假设的理想化平行眼平移视差⁵,⁸,²⁵。这需要物理精确的双眼几何建模以及具备鲁棒任意泛化能力和实时计算能力的AI，使光场输出能够适应任意双眼位置（更多分析和讨论见方法部分）。

在实践中，在实际观看几何下，我们将双眼建立为针孔相机模型（pinhole camera model），朝向光场中心并平行于地平面（图2a和扩展数据图2）。然后推导六维（six-dimensional, 6D）位姿矩阵，通过针孔成像和透视变换建立光场与双眼成像平面之间的对应关系（图2d；几何、计算和校准细节见方法部分和补充信息）。这将作为任意双眼观看的眼球几何编码（ocular geometric encoding）的物理建模基础。通过符合生物学原理的物理模拟，光场变化诱导几何一致的双眼视差，形成在广泛空间范围内生成连续运动视差的计算基础。

## 光场生成

我们采用光场传输装置作为显示原型（图2b和补充图1），对所提出的SBP利用方案进行实际验证。利用实时最优光场计算的公式，EyeReal将显示功能主要转移到算法的计算负载上，使硬件免于过度负担。其原型仅需多层光场显示结构即可提供与自然透视线索一致的真实光场，无需额外复杂或定制光学组件。在这里，我们使用相位变化来编码光场不同深度区域内的光学信息，由于乘法衰减²²，这在光学效率上优于强度调制。根据马吕斯定律（Malus's law）（图2c），在偏振器之间放置液晶堆叠后，背光照射后发射光场的光强 $I$ 可表示为：

$$I = I_0(l) \sin^2\left(\sum_{d \in D} \phi_d\right), \quad l \in F_t \cap \bigcup_{d \in \{d_k\}} d \quad (3)$$

其中 $d_k$ 表示最近的平面深度，$F_t$ 是当前视锥场；$l$ 表示视锥场中的发射光线，$I_0(l)$ 是后偏振器背光产生的 $l$ 的原始强度；$D$ 是所有深度样本的集合；$\phi_d$ 是 $l$ 与深度 $d$ 处光学图案的相交相位。

我们基于双眼观看开发最优光场计算，将其作为具有眼球几何编码的可学习相位分解模型（图2e）。通过晶状体的视网膜图像位于眼睛的像素坐标系中，这并非光场坐标系中深度平面的最直接物理信息。眼球几何编码通过6D眼球位姿引入逆透视变换，将双眼图像统一为几何归一化的平面扭曲（planar warping）（数学细节见补充信息），这通过该几何先验促进了后续的可学习分解，并赋予系统动态显示的角度无关能力。然后我们训练一个轻量级卷积神经网络（convolutional neural network, CNN），基于平面扭曲高效计算光学图案，并通过结构化光学损失函数（structured optical loss function）进行优化（扩展数据图3；更多架构、优化和训练细节见方法部分）。

## 实验结果

理想的自动立体显示取决于几个基本感知属性，包括立体视觉（自然涉及集合）、运动支持和调节²⁶。其中，理想的运动支持对应于连续运动视差，实现沉浸式3D感知的无缝过渡。我们首先通过获取多尺度光场数据集并评估由此产生的自动立体效果，评估EyeReal生成双眼视差的能力。对于计算机生成内容，我们评估了对象级（扩展数据图4a,b）和场景级（图3a）重建。对真实世界捕获的类似评估涵盖了相似的尺度，从日常场景（图3b和扩展数据图5a–d）到广域地标（扩展数据图6a,b）。所有场景中一致的高质量双眼输出表明EyeReal有效的视差合成能力，不受特定视点和位置限制。除了基本的双眼合成，我们还评估了EyeReal生成感知完整3D观看所需的全空间范围立体视差维度的能力。现有大规模自动立体解决方案由于固有的SBP约束不得不牺牲某些视差维度，而EyeReal在运动方向和空间轨迹上保持一致的输出。在多种多方向输入下，它表现出高度稳定、视角一致的预测（图3c和补充视频1和2），涵盖水平、垂直和径向维度。这些输出是实时生成的（图4e和补充视频4），实现跨任意空间方向的流畅运动适应。相同孔径下的焦栈结果（图3d）表明，EyeReal支持焦距视差，在不同焦距上具有深度依赖的呈现。全视差支持与实时计算响应性表明，所提出的AI赋能动态SBP利用方法适用于在广泛空间和内容范围内的自然观看条件下实现裸眼3D显示。

除了算法模拟，EyeReal的实际3D显示能力还通过特定案例的实验验证进行了评估，其中使用显示原型再现了具体光场（见方法部分和扩展数据图7的物理硬件设置）。捕获了一系列全面的照片，以在统一场景内表征3D显示性能的各个方面，从而实现整体评估。左眼和右眼视图在物理设备上表现出可辨别的视觉分离和清晰的结构描绘（图3e左，以及补充视频1和2）。对于全方向观看，在视觉场中的多维空间运动下，视图一致性和保真度保持稳定（图3e右，以及补充视频3）。物理焦距评估显示出清晰的深度选择性，前聚焦（图3f左）使近处物体锐化并使背景模糊，而后聚焦（图3f右）使远处元素清晰同时软化近处元素。这些结果表明EyeReal的显示表现出真正的焦距辨别（补充图2），而非深度无关的虚拟化，有助于缓解扩展现实中常见的聚散-调节冲突（vergence-accommodation conflict, VAC）³⁷,³⁸。此外，我们演示了动态内容的实时渲染（补充视频4），反映了AI赋能计算所带来的卓越速度，展示了其有前景的应用潜力。这些仅使用消费级组件的真实世界演示证实了EyeReal在物理实践中的理论优势及其实际应用的可行性。

## 基准测试

SBP的固有稀缺性和被动使用使现代裸眼3D显示器局限于在特定控制下容纳有效视点，这些控制体现在多个空间粒度上。虽然全息显示等小规模解决方案似乎不适用于实际应用，但这种基本约束在大规模显示器中持续存在，无论采用视角分割（view-segmented）还是视角密集（view-dense）自动多视方案。在局部和全局变化尺度上实现一致性能仍然是实现理想、无限制3D观看的重要基准。现代视角分割自动多视使用定制平板的光路改变，产生多个视点复用段。这种共享区间投影作为平板显示器的特征，略微扩展了观看角度但引入了视图不一致性。具体而言，每只眼睛在其微小邻近区域内只有一个有效视点，其他区域必须通过该视点的透视变换来近似视差。观察到这种近似非常有限（图4a左），高质量范围（<20 mm）甚至小于眼睛直径（约25 mm）。这些具有预定义观看段的显示器容易出现系统预设眼睛位置与实际瞳距（interpupillary distance, IPD）之间的不匹配，导致明显的视觉不一致和畸变引起的不适³⁹,⁴⁰（图4a左中的大蓝色区域）。值得注意的是，这也解释了为什么典型的基于跟踪的定向显示器⁴¹遭受同样的问题，因为它们的有效性仅限于瞬时跟踪的视点而非眼睛的更广泛邻域，使其对检测误差和自然眼动脆弱。相比之下，通过优化眼睛周围的光场生成，EyeReal在眼睛周围的广阔区域内确保高质量一致性和可变运动容差（图4a右），为沉浸式3D观看提供鲁棒基础。EyeReal在未见场景和新头部姿态上进一步保持鲁棒性，在观看变化中保持稳定的渲染质量（图4b）。

对称地，视角密集模型在固定的狭窄观看区域使用SBP，其中有效视点密集化确保该受限区域内的平滑性和真实感。这种近似依赖于平行眼的过度理想化假设，将双眼视差简化为纯粹的偏移，但在视差效应具有不可忽略的旋转变形的情况下（如较近观看距离或过度倾斜方向）面临高度挑战。基于分层光场显示与不同计算技术的现有方法，包括基于非负张量分解（non-negative tensor factorization, NTF）⁴³的迭代视角密集（iterative-based view-dense, IVD）方法⁵,²¹,⁴²和基于神经网络的视角密集（neural-based view-dense, NVD）进展⁸,²⁵，无法在其专业观看场景之外泛化（图4c,d），特别是在较近观看范围内。相比之下，EyeReal凭借对任意双眼观看的精确物理建模，在视觉场的所有范围内表现出优越性能。这表明，与上述方法相比，在不改变光学设计或引入额外计算机制的情况下，EyeReal所观察到的进步源于所提出的SBP有效利用。此外，EyeReal在保持高性能的同时实现实时运行速度，与先前代表性方法相比，在亚秒范围内实现了一到两个数量级的速度提升（图4e）。模型加双眼成像的平均帧率（无量化或专用算子加速等附加功能）为50.2帧/秒。这种局部-全局一致的高性能和低延迟组合验证了所提出的SBP利用方案的有效性。除了局部和全局尺度上的空间性能表征外，EyeReal的深度感知连续性还通过测量不同深度上的焦距辨别进一步评估，这些深度不限于光学层平面，并显示出在其对应焦距深度处具有清晰峰值的平滑过渡（图4f）。在更深层次上，我们通过随机采样极密集点云（强调水平宽度，垂直和径向维度类似）定量评估整个视觉场的任意视图性能（图4g）。几乎全部突出的性能分布表明EyeReal对任意视点的计算能力，在数值上验证了我们的SBP优化方案具有远超100°的超宽观看角度和无缝运动范围，能够在大显示尺寸下实现完全自然无限制的内容观看。

## 讨论

EyeReal的方法将物理原理与基于AI的数学模型相结合，实现动态最优SBP利用，使用具有眼球几何编码的神经网络实时计算眼睛周围的最优光场。尽管现代3D显示技术从根本上受限于有限的光学容量，阻碍了图像尺度和观看范围的同时扩展，但EyeReal通过持续计算优化最大化可用光学信息的有效利用，从而在现有物理极限内实现大成像尺寸和宽观看角度的实际共存。

在追求更宽观看角度的裸眼3D体验方面，主流解决方案要么依赖近眼设备，要么在主流自动立体系统中采用复杂光学架构。相比之下，EyeReal采用AI驱动策略，其中广角支持通过计算而非额外硬件复杂性实现，可直接兼容传统LCD面板，并易于在消费级显示和计算平台上部署。这为具有商业和学术相关性的下一代裸眼3D应用提供了一条实用且经济高效的途径。值得注意的是，EyeReal以优化质量重建眼睛周围的真实光场和焦距视差，消除了IPD不匹配和VAC，这是现代扩展现实系统中不适的两个主要原因。

EyeReal开发的SBP利用方案提供了普遍有效的科学视角。我们相信，这种在有限SBP下动态最优光场呈现的模型在当前光学系统能力内对于实现大规模裸眼3D显示器仍然有效且可扩展。尽管EyeReal目前专注于优化SBP利用以概念验证理想的单人双眼观看裸眼3D显示，但该方法还有望通过集成时间复用⁵,⁴⁴和定向背光¹,⁴⁵等技术来适应多用户，以解决相关挑战。尽管当前分层显示原型允许在环境光条件下观看，但集成场序彩色²²,⁴⁶或Mini-LED⁴⁷可进一步提高光学效率和对比度以用于实际部署。更广泛地说，所提出的SBP利用方案在其他光场显示技术（如大规模可更新全息显示）中也显示出前景。这种动态生成最优光场确保了在大成像空间、宽观看角度下的高空间频率和深度线索感知之间的平衡共存，尽管这一切都在有限的SBP可用性内。

动态SBP利用方案结合物理原理和AI赋能的光学计算，据我们所知，首次实现了具有无缝超宽观看范围的实时3D显示的大规模演示，为真正自然的裸眼3D显示开辟了道路。

## 方法

### SBP利用分析

由于固有的SBP稀缺性，现有3D显示方法被迫做出静态折衷，每种方法在显示结果中强调特定方面而牺牲其他方面（更多分析和比较细节见补充表1和补充信息）。例如，全息显示通过将显示光场显著压缩至厘米级区域（约1–2 cm²）来保持完整的3D重建，确保广角、高质量光学内容但变得实际上不可扩展³⁰。相比之下，自动多视显示保持更适合自然观看场景的常见显示尺寸（约0.1–0.2 m²），但必须限制其有效观看角度。在该类别中，视角密集解决方案使用多层架构以高度受限的观看区域为代价提供连续和真实的光学生成。或者，视角分割解决方案使用单面板光学²¹,²³,⁵¹,⁵²实现宽水平观看角度，以离散方式分散可用SBP，牺牲垂直和径向维度的立体视差以及焦距视差，尽管这种全视差的损失不可避免地损害沉浸感和视觉舒适度³⁷,⁴⁰。

从根本上说，这些现有方法的有限实用性源于它们对稀缺SBP的被动使用，试图同时静态适应各种观看场景。这些静态近似本质上与SBP本身的极端稀缺性相冲突，即使通过AI增强，这一点也不会改变（补充表2）。认识到这一科学约束，显然需要主动、动态地使用有限的SBP，即在每个时刻将光学资源精确用于最迫切需要的地方。在实践中，这意味着在目标眼睛位置周围重建准确的双眼光场，因为双眼视差是人类深度感知的基本基础。值得注意的是，这种动态模型不依赖于眼动追踪来合成虚拟视差（如传统眼动追踪系统的常见做法），因为这些系统仅响应瞬时视点位置，由于跟踪噪声和随机眼动，响应通常表现出显著误差。相反，这里合理有效的解决方案需要为双眼视点及其邻域准确一致地生成真实物理光场，眼动追踪主要服务于引导定向传输而非生成严重依赖跟踪精度的虚拟内容。虽然SBP原则上支持这种局部化生成，但将光学输出精确适应眼睛邻域内任意和广泛视图仍然具有挑战性。为解决这个问题，我们开发了物理精确的双眼几何建模和基于深度学习的数学模型，能够实时计算光场输出。为此，EyeReal在广泛观看范围内将光学输出精确适应任意双眼位置，并通过具有大规模成像、广角观看和全视差属性的光场传输装置进行了验证。这种动态SBP利用策略从而实现了长期渴望的裸眼3D显示的可能性。

### 眼相机建模与校准

给定光场坐标系中的眼球位置，我们使用针孔相机模型（补充图3）模拟光场的视网膜成像过程。通常，我们将屏幕中心与物体所在光场中心对齐，默认眼睛朝向光场中心，即坐标系原点。为标准化，我们定义相机模型的z轴与视线方向相反。此外，为模拟正常观看条件，我们规定相机的x轴平行于物体所在的地面，与观察者和物体在同一世界中的相对位置一致。因此，眼相机的y轴是z轴和x轴所形成平面的法线。

我们最初获取RGB-D相机捕获的相对眼球位置。在将眼睛位置转换到光场坐标系的过程中，我们首先使用轻量级人脸检测器获得其二维（2D）像素坐标。结合固有相机内参和检测到的像素级深度信息，我们可以获得眼睛在相机坐标系中的3D坐标。对于一只眼睛，该过程可表述为：

$$\begin{bmatrix} x_c \\ y_c \\ z_c \end{bmatrix} = \begin{bmatrix} f_x & 0 & c_x \\ 0 & f_y & c_y \\ 0 & 0 & 1 \end{bmatrix}^{-1} \begin{bmatrix} u_e \\ v_e \\ 1 \end{bmatrix} z_c \quad (4)$$

其中 $u_e$ 和 $v_e$ 是眼睛的像素级位置；$(c_x, c_y)$ 是图像的光学中心，表示图像平面中心在相机坐标系中的投影坐标；$f_x$ 和 $f_y$ 是相机在x轴和y轴方向的焦距；$x_c$、$y_c$ 和 $z_c$ 表示变换后的相机坐标。

接下来是从真实世界眼睛坐标到数字光场世界的对齐。给定相机与显示装置之间的固定空间配置，这种对齐简化为估计投影矩阵 $M_c = [A|t_c] \in \mathbb{R}^{3 \times 4}$，将坐标从相机变换到光场。基于自动立体的特性，我们设计了一种基于可逆光路特性的简单方便的校准方法（扩展数据图1）。我们在光场坐标系中选择 $N$ 个校准点，这些点也满足RGB-D相机的视野。我们将对应于视点的光场图像替换为校准标记（补充图4），并将其作为神经网络输入以生成相应的分层图案。由于图案只能在输入视点处形成最佳立体效果，相反，当观看者在硬件设备屏幕上以一定角度用一只眼睛看到完全重叠（此时叠加颜色也最厚）的矩形时，相机捕获的当前3D眼相机坐标 $c_i \in \mathbb{R}^3$ 与校准点的世界坐标 $w_i \in \mathbb{R}^3$ 形成一一对应。我们基于 $K$ 对对应校准点，通过最小二乘回归求解 $M_c$（补充图5）：

$$[A, t_c] = \arg\min_{A \in \mathbb{R}^{3 \times 3}, t_c \in \mathbb{R}^3} \sum_{i=1}^{K} \|A c_i + t_c - w_i\|_2^2 \quad (5)$$

其中 $c_i \in \mathbb{R}^3$ 和 $w_i \in \mathbb{R}^3$ 分别表示相机和光场坐标系中的第 $i$ 个校准点。一旦获得 $M_c$，光场坐标系中的眼睛位置 $P_e$ 通过齐次变换计算：

$$P_e = M_c \begin{bmatrix} x_c \\ y_c \\ z_c \\ 1 \end{bmatrix} = [A, t_c] \begin{bmatrix} x_c \\ y_c \\ z_c \\ 1 \end{bmatrix} = \begin{bmatrix} A & t_c \\ 0 & 1 \end{bmatrix} \begin{bmatrix} x_c \\ y_c \\ z_c \\ 1 \end{bmatrix} \quad (6)$$

### 眼睛-光场对应关系

根据上述眼相机模型的几何约定，我们可以计算从构建的眼相机坐标系到光场坐标系的投影矩阵 $M_e = [R_e|t_e]$。如扩展数据图2a所示，屏幕中心是光场坐标系的原点 $O$。对于一般情况，我们假设所有坐标系都是右手系，地平面平行于xOy平面。基于它们的特殊位置关系，我们可以得到分别沿z轴和x轴的一对平凡向量 $r_z$ 和 $r_x$。具体而言，眼相机坐标系的z轴是 $OP_e$ 方向，x轴平行于光场坐标系的xOy平面：

$$r_z = OP_e, \quad r_x = r_z \times O, \quad r_y = r_z \times r_x \quad (7)$$

从光场坐标系到眼相机的旋转矩阵可以由这三个平凡向量的单位向量作为其列向量构成：

$$R_e = \begin{bmatrix} \frac{r_x}{\|r_x\|_2}, \frac{r_y}{\|r_y\|_2}, \frac{r_z}{\|r_z\|_2} \end{bmatrix}^T \quad (8)$$

这里 $\|\cdot\|_p$ 表示应用于这些平凡向量的 $\ell_p$ 向量范数。平移矩阵是眼睛位置向量：

$$t_e = OP_e = r_z \quad (9)$$

然后我们将对应于双眼观看的光场图像投影到每个层平面（补充图6）。在眼相机预定义FOV和 $H \times W$ 像素尺寸成像平面下，我们可以首先推导出以像素为单位的焦距 $f_{pix}$：

$$f_{pix} = \frac{\max(H, W)}{2\tan(FOV/2)} \quad (10)$$

屏幕平面位置 $\mathcal{P} := \{(x_i, y_i, z_i)\}_{i=1}^n$ 是超参数化的。为方便起见，我们定义深度维度平行于光场的某个轴，即图2b所示的x轴，这样我们可以通过下式确定 $x_i$：

$$x_i = \frac{n-1}{N-1}(d_{far} - d_{near}) + d_{far} \quad (11)$$

其中图案平面索引 $n \in \{1, \ldots, N\}$；$d_{near}$ 和 $d_{far}$ 分别表示光场的最近和最远深度。我们可以确定每个图案平面四个角点对应的眼相机处相对坐标 $\mathcal{P}' := \{(x'_i, y'_i, z'_i)\}_{i=1}^n$：

$$[x'_i, y'_i, z'_i, 1]^T = \begin{bmatrix} R_e^T & -R_e^T t_e \\ 0 & 1 \end{bmatrix} [x_i, y_i, z_i, 1]^T \quad (12)$$

基于方程（4），计算它们的像素坐标：

$$u'_i = -f_{pix}\frac{x'_i}{z'_i} + \frac{W}{2}, \quad v'_i = f_{pix}\frac{y'_i}{z'_i} + \frac{H}{2} \quad (13)$$

这里，我们补偿两个坐标系x轴方向相反的负号，并让 $c_x = W/2$ 和 $c_y = H/2$ 用于一般情况。来自新角坐标 $\mathcal{Q}' := \{(u'_i, v'_i)\}_{i=1}^n$ 的2D差异表示与原始位置 $\mathcal{Q} := \{(0,0), (W,0), (W,H), (0,H)\}^n$ 相比的成像偏移。通过这种方式，我们可以基于这四个角点对建立透视变换的八个未知量的方程。求解的变换矩阵表示从图案到眼睛的2D对应关系。

### 神经网络架构

眼球几何编码基于双眼位姿将来自每个眼相机的视图图像扭曲到多层屏幕上，建立几何统一的归一化投影。网络输入是这组多层深度处的归一化平面扭曲。每个扭曲仅代表单视点下的亮度期望。网络通过双眼视图的期望空间分解为每个深度处的相位值，这可以视为方程（3）在单个周期内的逆过程。由于背光源均匀照明，光场变化可以映射为周期内相位的有限积分。这使得其逆分解等价于通过连续应用一组学习的3×3卷积核的可微隐藏空间，满足像素级相位排列不仅通过视点满足期望，而且在双眼视点之间独立的事实。网络中使用的非线性激活（即修正线性单元（rectified linear unit, ReLU））在前向传播过程中通过中间非负筛选进一步滤除负相位分量。

具体设计上，网络是全卷积架构。它包括一个初始输入层，随后是五个下采样块和五个对应的上采样块，最后是输出层。每个块由两个卷积层组成，均使用统一的3×3卷积核。下采样时应用最大池化以扩大感受野，而上采样阶段使用双线性插值恢复空间分辨率。为实现残差学习，在下采样和上采样路径之间空间维度匹配的卷积层之间建立跳跃连接。输入层配置为接受双眼RGB图像，产生六通道输入。为保持计算效率，输入层通道数设为32，下采样层中通道宽度按照公式 $32 \times 2^i$ 逐步增加，其中 $i$ 表示下采样块的索引。利用图形处理单元（graphics processing unit, GPU）计算的快速发展，嵌入这些轻量级元素的神经架构可以以数量级更快的速度执行计算。

### 结构化损失优化

尽管提出了基于物理的数学模型，但AI模型的优化目标应详细阐述以实现准确的光场近似。我们将结构化损失设计分为三部分以实现多层面约束。基本损失函数用于衡量基于预测分层相位图的每个视点光路叠加形成的聚合图像的一致性。这里，我们通过 $\ell_1$ 范数建模数据保真度，其稀疏性有助于恢复光场边缘和轮廓处的高频相位细节，而其对异常值的不敏感性有助于防止对特定视点的过拟合⁵³。具体而言，我们计算预测图案的聚合结果 $I' \in \mathbb{R}^{S_k \times C}$ 与期望眼睛光强 $I \in \mathbb{R}^{S_k \times C}$ 之间的逐元素差异，其中 $C$ 表示RGB通道，为简单起见我们用 $S_k$ 表示发射横截面积 $F_t \cap d_k$ 的值。基本损失可表述为：

$$\mathcal{L}_{intensity} = \sum_{\rho' \in I', \rho \in I} \|\rho' - \rho\|_1 \quad (14)$$

其中 $\|\cdot\|_p$ 表示应用于逐像素亮度向量 $\rho' \in \mathbb{R}^C$ 及其匹配真值 $\rho$ 的 $\ell_p$ 向量范数。

作为输入的归一化平面扭曲仅反映来自单个视点的透视光强，仅强制与真值的强度一致性无法有效约束双眼视图之间的互斥性。来自一只眼睛的视图特定信息不可避免地作为噪声泄漏到另一只眼睛，这可以通过互斥约束来缓解。遵循图像质量的结构评估⁵⁴，第二个损失函数从物理上考虑发射光场的局部对比度和结构，并将其乘积设为整体互斥度量，应近似为1。第二个损失 $\mathcal{L}_{mutex}$ 可表述为：

$$\mathcal{L}_{mutex} = 1 - \left(\frac{2\sigma_{I'I'} + \xi}{\sigma_{I'}^2 + \sigma_I^2 + \xi}\right)^p \left(\frac{\sigma_{I'I} + \xi/2}{\sigma_{I'}\sigma_I + \xi/2}\right)^q \quad (15)$$

这在聚合结果和目标图像的方差 $\sigma_{I'}$、$\sigma_I$ 和协方差 $\sigma_{I'I}$ 之间建立联系。这里，$p$ 和 $q$ 分别表示对比度和结构的相对重要性。我们让它们都等于1，认为这两个方面应同等考虑。$\xi$ 是防止计算为零的系统误差。为简单起见，我们假设 $\xi_1 = 2\xi_2 = \xi$。通过约束两幅图像局部区域中像素分布和波动趋势的差异，当前视点的相位近似将关注来自其他视点的噪声伪影并将其平滑和消除。

由于光相位的周期性，模型训练中存在无限多个平凡但非广义的解，因为可能陷入局部最优拟合。因此，在模型训练的早期阶段，我们计算来自纯黑图案的视锥逐元素差异 $\mathcal{L}_{lowfreq}$，这是第一个正周期的起点，强制模型在最低频率表示空间内收敛，使分层图案的相位图也符合RGB分布。辅助损失函数可列为：

$$\mathcal{L}_{lowfreq} = \sum_{i=1}^{S_k} \alpha \left\|\sum_{\phi_d \in \Phi_d} \phi_d\right\|_1 \quad (16)$$

这里，$\Phi_d$ 表示当前视锥场 $F_t$ 与平面深度 $d$ 相交区域内所有光路的总相位集。辅助正则项将乘以随训练时间指数衰减的因子 $\alpha$：

$$\alpha := \begin{cases} \gamma^{1-4\gamma} & 0 < \gamma \leq r \\ 0 & r < \gamma \leq 1 \end{cases} \quad (17)$$

其中 $\gamma$ 是当前迭代与总迭代的比例。这将在预设的较早步骤为0，以完全消除抑制，使其在模型训练收敛的中后期不受影响。

对这些优化组件进行消融研究并可视化，以进一步理解EyeReal在光学显示中的功能及其底层行为。强调基本强度一致性的基本损失被证明对保持保真度至关重要，而互斥度量损失通过提高对另一视点噪声的抗扰性来增强结构一致性（扩展数据图3a）。此外，我们可视化了低频正则化损失的消融结果（扩展数据图3b），显示其在引导网络关注通用相位分布而非反直觉过拟合模式方面的有效性。进一步可视化网络在不同深度处计算的相位图案，显示每个图案中清晰的深度对齐高亮（扩展数据图3c）。这些关注区域表明，具有结构化优化的神经网络已准确学习了局部深度信息的有效表示，这与光场的物理深度结构一致。

### 光场数据集构建

适用于真实观看的光场数据集的一个关键要求是包含从不同视点捕获同时聚焦于同一空间点的立体相机对。然而，这些数据特征在现有公共光场数据集中不直接可用，因为它们的多视图数据仅限于像素级差异，无法充分模拟人眼感知场景的方式。为确保我们的基于学习的数学模型在各种真实世界观看场景中的鲁棒泛化和有效性，我们精心开发了一个具有复杂性和多样性特征的大规模数据集。作为泛化基础，我们数据集的基础组件专注于捕获广泛的对象几何和外观。我们从uCO3D⁵⁵中纳入了大量几何丰富且不常见的对象，因其独特的对象集合多样性。我们策划了3,000个多样化对象的集合，并为每个对象生成500个立体图像对，因为泛化优先级是涉及不同对象的场景数量而非视点数量。这部分作为确保颜色、纹理和形状多样性的鲁棒基础。为进一步丰富数据集的复杂性和规模，我们整合了来自相关研究⁴⁸⁻⁵⁰,⁵⁶⁻⁶⁰和在线资源的额外精选代表性场景，每个包含数千个立体图像对。这些补充场景极大地拓宽了数据集的环境复杂性和空间尺度，涵盖从合成虚拟环境到真实世界捕获的场景。场景在尺度上差异很大，包括复杂的房间级室内和广阔的城市级景观。此外，它们表现出多样的光照条件和反射材料，包括室内人工照明、室外自然光照以及昏暗或微弱照明的场景。实验结果验证，使用这一严格构建的数据集训练的模型实现了显著的泛化能力，包括各种未见场景和未知头部姿态，在推理速度和输出质量方面没有任何明显妥协。

我们开发了一种光场数据准备方法以实现更合适的观看模拟，并使用3D空间中的极坐标系来方便数据配置。对于一般情况，人们面向屏幕站立观看，确保连接眼睛的线平行于地面，从而垂直于屏幕较短边。如扩展数据图2b所示，我们定义屏幕到眼睛方向为x轴，沿该轴采样多个深度平面，并分别指定水平和垂直轴为y轴和z轴。我们初始化一个形状像截锥体的前视点云，其中每个点表示双眼之间的中点。从中心到每只眼睛的距离记为 $R$，从中点到z轴的角度为 $\phi$，到y轴的角度为 $\theta$。因此，假设瞳距为 $d$，我们可以推导出笛卡尔坐标系中每个点的坐标如下：

$$r = \sqrt{(R\sin\phi)^2 + (d/2)^2}, \quad \delta = \arctan\frac{d}{2R\sin\phi} \quad (18)$$

$$x_r = r\sin(\theta - \delta), \quad x_l = r\sin(\theta + \delta) \quad (19)$$

$$y_r = r\cos(\theta - \delta), \quad y_l = r\cos(\theta + \delta) \quad (20)$$

$$z_r = z_l = R\cos\phi \quad (21)$$

由于数据集采集的场景特定变化和光场显示主体空间尺寸的不一致性，将物理世界映射到数字光场域的缩放因子和光场体积的纵向厚度都表现出显著可变性。具体而言，我们记缩放因子为 $s$，将光场的物理屏幕宽度转换为其对应的数字表示，光场的物理深度范围为 $d_{thick}$，随场景中的主体距离而变化（补充表3）。在此之前，我们对每个场景应用补偿矩阵 $M_{comp}$ 以标准化重建光场的朝向（补充表4）。这种变换重新对齐原本非结构化的坐标系，使目标对象的主观看轴始终面向正x方向。

### 训练与实现细节

网络在我们构建的光场数据集上使用32块NVIDIA Tesla A800 GPU训练40个epoch。在第一个epoch使用学习率预热策略，随后在剩余训练期使用余弦衰减计划。批量大小设为8，每批包含四个对象级和四个场景级样本，以在细粒度和全局空间上下文中保持平衡的学习信号。鉴于场景级数据集相对较小，在完全遍历后循环复用，以确保持续暴露和对优化过程的平衡贡献。

为捕获真实世界3D结构的多样性并增强模型的泛化能力，我们构建了一个训练语料库，整合了异构几何和光度条件下的对象级和场景级数据。具体而言，我们从uCO3D数据集随机采样3,000个对象级场景，并包括从公开可用资源重建的15个额外场景级环境。验证集包括150个未见对象级实例和2个未见场景级环境。对于训练数据集，每个对象级场景从多样、随机采样的视点渲染为500个立体图像对。每个场景级环境贡献1,500个立体对，从而广泛覆盖空间配置和视角依赖的视觉外观。在验证数据集中，每个对象级实例渲染为20个立体对，而每个场景级环境贡献1,500个对，总共产生6,000个立体图像用于评估。

对于消融研究，我们策划了一个包含6,000个立体对的训练集，涵盖150个对象级实例（每个20对）和6个场景级环境（每个500对）。我们训练了三个模型变体，分别仅使用强度损失、仅使用互斥损失以及两者的组合，并在验证集上定量评估。为评估泛化性，我们从相同场景构建了等效数据集但扰动头部姿态。在偏航、俯仰和滚转轴上独立应用高达±10°的随机扰动，引入姿态多样性以模拟真实观看变化。对于全局尺度空间性能比较，我们构建了一个包含3,000个对的图像数据集，涵盖多种距离-方向组合。对于IVD基准，我们从10 cm到150 cm以20 cm间隔采样了1,400个对。对于NVD基准，我们按观看角度分类了1,600个对，包括正面和倾斜视角以及跨越30–130 cm的四个距离区间。我们将30–70 cm指定为近距离范围，90–130 cm指定为远距离范围。

对于人眼，距注视点超过30°的部分称为周边视觉，通常称为眼睛的余辉，实际上是人不敏感的范围。因此，当我们构建眼相机模型时，将其FOV设为40°以实现更好的视觉存在感。我们设置 $\phi \in [60°, 120°]$、$\theta \in [40°, 140°]$ 和 $R \in [0.3, 1.5]$ 米以适应正常观看情况。我们使用高效的神经渲染方法⁵⁹从3D目标生成丰富的训练数据。对于双眼定位部分，我们使用OpenCV中内置的轻量级人脸检测器⁶¹获取每只眼睛的位置。互斥损失中避免分母为零引起系统误差的变化常数 $\xi$ 表述为 $\xi = (kL)^2$，其中 $k = 0.003$，$L$ 表示像素的动态范围，归一化为1。低频损失中抑制消除时间比 $r$ 设为0.3。所有实验在1,920 × 1,080像素分辨率的输入上评估，我们使用单个NVIDIA RTX 4090作为实际推理的算法执行GPU。

### 显示系统的硬件设计

用于真实世界演示的显示原型（扩展数据图7）使用BOE TFT-LCD，分辨率为1,080 × 1,920作为光场显示屏幕，一个LCD像素的间距为0.27 mm。有效物理成像面积为518.4 mm × 324 mm，实际物理尺寸为528 mm × 337.9 mm，制造误差为±0.7 mm。我们在最前屏幕前面和最后屏幕背面贴附正交取向的偏振膜以产生偏振光场。屏幕使用白色光源作为背光源。我们使用的RGB-D相机是Microsoft Xbox Kinect V2。其彩色相机分辨率为1,920 × 1,080，深度相机分辨率为512 × 424，深度测量范围为0.5–4.5 m。对于硬件，我们使用5 mm厚的亚克力板固定和 alignment 每个屏幕，并使用铝型材作为承重结构。用于演示的概念显示器使用 $N = 3$ 块LCD屏幕，层间距离为3 cm，使用HDMI（高清多媒体接口）协议传输成像信息，在单个NVIDIA RTX 4090 GPU上运行。

## 数据可用性

本研究期间生成的所有数据，包括主要结果和训练/测试程序，均可在论文及其补充信息中获得。图表使用Python、Matplotlib、Microsoft PowerPoint和Adobe Photoshop生成和处理。我们的光场数据集可在GitHub（https://github.com/WeijieMax/EyeReal）获取。以下图表和补充材料使用了公开可用的数据集或模型：图2a，https://graphics.stanford.edu/data/3Dscanrep；图2b，https://www.thingiverse.com/thing:2494680；图3a、扩展数据图3c和补充视频1和2，https://www.fab.com/listings/4898e707-7855-404b-af0e-a505ee690e68；图3b，https://drive.google.com/drive/folders/1vh0mSl7v29yaGsxleadcj-LCZOE_WEWB；图3c，https://blendswap.com/blend/23962；图3d和扩展数据图3b，https://drive.google.com/drive/folders/1cK3UDIJqKAAm7zyrxRYVFJ0BRMgrwhh4；图3e,f、补充视频3和4以及补充图6，https://blendswap.com/blend/17994；扩展数据图4a，https://blendswap.com/blend/23125；扩展数据图4b，https://blendswap.com/blend/8261；扩展数据图6a,d，https://github.com/Phog/DeepBlending；扩展数据图6b，https://www.tanksandtemples.org；扩展数据图6c，https://github.com/google-research/multinerf。

## 代码可用性

支持本研究发现的计算机代码可在GitHub（https://github.com/WeijieMax/EyeReal）获取。与图3a、扩展数据图3c和补充视频1和2相关的代码可在GitHub（https://github.com/city-super/MatrixCity）获取。

## 参考文献

1. Fattal, D. et al. A multi-directional backlight for a wide-angle, glasses-free three-dimensional display. *Nature* **495**, 348–351 (2013).
2. Dodgson, N. A. 3D without the glasses. *Nature* **495**, 316–317 (2013).
3. Tay, S. et al. An updatable holographic three-dimensional display. *Nature* **451**, 694–698 (2008).
4. Shi, L., Huang, F.-C., Lopes, W., Matusik, W. & Luebke, D. Near-eye light field holographic rendering with spherical waves for wide field of view interactive 3d computer graphics. *ACM Trans. Graph.* **36**, 236 (2017).
5. Wetzstein, G., Lanman, D., Hirsch, M. & Raskar, R. Tensor displays: compressive light field synthesis using multilayer displays with directional backlighting. *ACM Trans. Graph.* **31**, 80 (2012).
6. Hua, J. et al. Foveated glasses-free 3D display with ultrawide field of view via a large-scale 2D-metagrating complex. *Light Sci. Appl.* **10**, 213 (2021).
7. Shi, L., Li, B., Kim, C., Kellnhofer, P. & Matusik, W. Towards real-time photorealistic 3D holography with deep neural networks. *Nature* **591**, 234–239 (2021).
8. Maruyama, K., Takahashi, K. & Fujii, T. Comparison of layer operations and optimization methods for light field display. *IEEE Access* **8**, 38767–38775 (2020).
9. Holliman, N. S., Dodgson, N. A., Favalora, G. E. & Pockett, L. Three-dimensional displays: a review and applications analysis. *IEEE Trans. Broadcast.* **57**, 362–371 (2011).
10. Azuma, R. T. A survey of augmented reality. *Presence* **6**, 355–385 (1997).
11. Gopakumar, M. et al. Full-colour 3D holographic augmented-reality displays with metasurface waveguides. *Nature* **629**, 791–797 (2024).
12. Sutherland, I. E. The ultimate display. In *Proc. IFIP Congress* Vol. 2, 506–508 (SciSpace, 1965).
13. Greivenkamp, J. E. *Field Guide to Geometrical Optics* (SPIE, 2004).
14. Yu, H., Lee, K., Park, J. & Park, Y. Ultrahigh-definition dynamic 3D holographic display by active control of volume speckle fields. *Nat. Photon.* **11**, 186–192 (2017).
15. Dorrah, A. H. et al. Light sheets for continuous-depth holography and three-dimensional volumetric displays. *Nat. Photon.* **17**, 427–434 (2023).
16. Li, J., Smithwick, Q. & Chu, D. Holobricks: modular coarse integral holographic displays. *Light Sci. Appl.* **11**, 57 (2022).
17. Wang, D. et al. Liquid lens based holographic camera for real 3D scene hologram acquisition using end-to-end physical model-driven network. *Light Sci. Appl.* **13**, 62 (2024).
18. Shigematsu, O., Naruse, M. & Horisaki, R. Computer-generated holography with ordinary display. *Opt. Lett.* **49**, 1876–1879 (2024).
19. van Berkel, C. & Clarke, J. A. Characterization and optimization of 3D-LCD module design. In *Proc. SPIE* **3012**, *Stereoscopic Displays and Virtual Reality Systems IV* 179–186 (SPIE, 1997).
20. Stern, A. & Javidi, B. Three-dimensional image sensing, visualization, and processing using integral imaging. *Proc. IEEE* **94**, 591–607 (2006).
21. Lanman, D., Hirsch, M., Kim, Y. & Raskar, R. Content-adaptive parallax barriers: optimizing dual-layer 3D displays using low-rank light field factorization. In *Proc. ACM SIGGRAPH Asia 2010 Papers* Article No. 163, 1–10 (ACM, 2010).
22. Lanman, D., Wetzstein, G., Hirsch, M., Heidrich, W. & Raskar, R. Polarization fields: dynamic light field display using multi-layer LCDs. In *Proc. 2011 SIGGRAPH Asia Conference* Article No. 186, 1–10 (ACM, 2011).
23. Kawakita, M. et al. 3D image quality of 200-inch glasses-free 3D display system. In *Proc. Stereoscopic Displays and Applications XXIII* Vol. 8288, 63–70 (SPIE, 2012).
24. Wang, S. et al. Salience guided depth calibration for perceptually optimized compressive light field 3d display. In *Proc. 2018 IEEE/CVF Conference on Computer Vision and Pattern Recognition* 2031–2040 (IEEE, 2018).
25. Sun, Y., Li, Z., Wang, S. & Gao, W. Depth-assisted calibration on learning-based factorization for a compressive light field display. *Opt. Express* **31**, 5399–5413 (2023).
26. Dodgson, N. A. Autostereoscopic 3D displays. *Computer* **38**, 31–36 (2005).
27. Xiong, J., Hsiang, E.-L., He, Z., Zhan, T. & Wu, S.-T. Augmented reality and virtual reality displays: emerging technologies and future perspectives. *Light Sci. Appl.* **10**, 216 (2021).
28. Goodman, J. W. *Introduction to Fourier Optics* (McGraw-Hill, 2005).
29. Lohmann, A. W., Dorsch, R. G., Mendlovic, D., Zalevsky, Z. & Ferreira, C. Space–bandwidth product of optical signals and systems. *J. Opt. Soc. Am. A* **13**, 470–473 (1996).
30. Park, J., Lee, K. & Park, Y. Ultrathin wide-angle large-area digital 3d holographic display using a non-periodic photon sieve. *Nat. Commun.* **10**, 1304 (2019).
31. Liu, Z. et al. Micro-light-emitting diodes with quantum dots in display technology. *Light Sci. Appl.* **9**, 83 (2020).
32. Li, G. et al. Space bandwidth product enhancement of holographic display using high-order diffraction guided by holographic optical element. *Opt. Express* **23**, 33170–33183 (2015).
33. Li, J. et al. High space-bandwidth-product (SBP) hologram carriers toward photorealistic 3D holography. *Laser Photon. Rev.* **18**, 2301173 (2024).
34. Lee, S., Jang, C., Moon, S., Cho, J. & Lee, B. Additive light field displays: realization of augmented reality with holographic optical elements. *ACM Trans. Graph.* **35**, 60 (2016).
35. Zhang, Z. et al. High-fidelity light-field display with enhanced information utilization by modulating chrominance and luminance separately. *Light Sci. Appl.* **14**, 78 (2025).
36. Kerlow, I. V. *The Art of 3D Computer Animation and Effects* (Wiley, 2009).
37. Hoffman, D. M., Girshick, A. R., Akeley, K. & Banks, M. S. Vergence–accommodation conflicts hinder visual performance and cause visual fatigue. *J. Vis.* **8**, 33–33 (2008).
38. Matsuda, N., Fix, A. & Lanman, D. Focal surface displays. *ACM Trans. Graph.* **36**, 86 (2017).
39. Wilcox, L. M. & Allison, R. S. Causes and consequences of IPD mismatch in XR devices. In *Proc. SID Symposium Digest of Technical Papers* Vol. 55, 182–185 (Wiley, 2024).
40. Kooi, F. L. & Toet, A. Visual comfort of binocular and 3D displays. *Displays* **25**, 99–108 (2004).
41. Huang, T., Han, B., Zhang, X. & Liao, H. High-performance autostereoscopic display based on the lenticular tracking method. *Opt. Express* **27**, 20421–20434 (2019).
42. Zhang, J., Fan, Z., Sun, D. & Liao, H. Unified mathematical model for multilayer-multiframe compressive light field displays using LCDs. *IEEE Trans. Visual. Comput. Graph.* **25**, 1603–1614 (2018).
43. Cichocki, A., Zdunek, R. & Amari, S. Nonnegative matrix and tensor factorization [Lecture Notes]. *IEEE Signal Process. Mag.* **25**, 142–145 (2007).
44. Liu, Z., Chen, Z., Zheng, C., Surman, P. & Sun, X. W. Naked eye three-dimensional display system based on time-multiplexed technology. *SID Symp. Dig. Tech. Pap.* **56**, 604–607 (2025).
45. Borjigin, G. & Kakeya, H. Autostereoscopic display for multiviewers positioned at different distances using time-multiplexed layered directional backlight. *Appl. Opt.* **60**, 3353–3357 (2021).
46. Chen, C.-H., Lin, F.-C., Hsu, Y.-T., Huang, Y.-P. & Shieh, H.-P. D. A field sequential color LCD based on color fields arrangement for color breakup and flicker reduction. *J. Disp. Technol.* **5**, 34–39 (2009).
47. Zhu, L. et al. High-brightness hybrid compressive light field display with improved image quality. *Opt. Lett.* **48**, 6172–6175 (2023).
48. Li, Y. et al. Matrixcity: a large-scale city dataset for city-scale neural rendering and beyond. In *Proc. IEEE/CVF International Conference on Computer Vision* 3205–3215 (IEEE, 2023).
49. Kerr, J., Kim, C. M., Goldberg, K., Kanazawa, A. & Tancik, M. LERF: language embedded radiance fields. In *Proc. International Conference on Computer Vision (ICCV)* 19729–19739 (CVF, 2023).
50. Mildenhall, B. et al. NeRF: representing scenes as neural radiance fields for view synthesis. In *Proc. European Conference on Computer Vision* (eds Vedaldi, A. et al.) Vol. 12346, 405–421 (Springer, 2020).
51. Wan, W. et al. Multiview holographic 3D dynamic display by combining a nano-grating patterned phase plate and LCD. *Opt. Express* **25**, 1114–1122 (2017).
52. Nam, D. et al. Flat panel light-field 3-D display: concept, design, rendering, and calibration. *Proc. IEEE* **105**, 876–891 (2017).
53. Zhao, H., Gallo, O., Frosio, I. & Kautz, J. Loss functions for image restoration with neural networks. *IEEE Trans. Comput. Imaging* **3**, 47–57 (2016).
54. Wang, Z., Bovik, A. C., Sheikh, H. R. & Simoncelli, E. P. Image quality assessment: from error visibility to structural similarity. *IEEE Trans. Image Process.* **13**, 600–612 (2004).
55. Liu, X. et al. Uncommon objects in 3D. In *Proc. Computer Vision and Pattern Recognition Conference* 14102–14113 (2025).
56. Hedman, P. et al. Deep blending for free-viewpoint image-based rendering. *ACM Trans. Graph.* **37**, 257 (2018).
57. Knapitsch, A., Park, J., Zhou, Q.-Y. & Koltun, V. Tanks and temples: benchmarking large-scale scene reconstruction. *ACM Trans. Graph.* **36**, 78 (2017).
58. Barron, J. T., Mildenhall, B., Verbin, D., Srinivasan, P. P. & Hedman, P. Mip-NeRF 360: unbounded anti-aliased neural radiance fields. In *Proc. IEEE/CVF Conference on Computer Vision and Pattern Recognition* 5470–5479 (IEEE, 2022).
59. Kerbl, B., Kopanas, G., Leimkühler, T. & Drettakis, G. 3D Gaussian splatting for real-time radiance field rendering. *ACM Trans. Graph* **42**, 139 (2023).
60. Irshad, M. Z. et al. NeO 360: neural fields for sparse view synthesis of outdoor scenes. In *Proc. International Conference on Computer Vision (ICCV)* (CVF, 2023).
61. Wu, W., Peng, H. & Yu, S. Yunet: a tiny millisecond-level face detector. *Mach. Intell. Res.* **20**, 656–665 (2023).

## 致谢

我们感谢H. Chen的讨论和反馈；L. Xu、H. Wang和X. Sun在稿件准备方面的协助；L. Jiang、B. Dai和Y. Li在部分数据集收集方面的帮助；K. Zheng、S. Rui和L. He在校准和视频拍摄方面的协助。本工作由上海人工智能实验室支持，并部分由复旦大学计算机科学与人工智能学院资助。W.O. 得到香港赛马会慈善信托基金资助的JC STEM Lab of AI for Science and Engineering和香港研究资助局（项目编号CUHK14213224）的支持。W.M. 和Z.Z. 在上海人工智能实验室实习期间完成了这项工作。

## 作者贡献

W.M. 和H.-S.Z. 构思了想法。W.M. 设计了具体系统设置，建立了整体框架，进行了实验评估，制定了硬件方案，准备了图表并撰写了论文。W.M.、Z.Z. 和C.Z. 实现了数据准备并进行了实验扩展。W.M.、Z.Z. 和H.-S.Z. 构建了显示原型。W.M. 和H.-S.Z. 进行了校准和真实世界视觉演示的捕获。W.O. 和H.-S.Z. 监督了研究。所有作者讨论了想法和结果，并对论文做出了贡献。

## 利益冲突

作者声明无利益冲突。

## 附加信息

**补充信息** 在线版本包含补充材料，可在 https://doi.org/10.1038/s41586-025-09752-y 获取。

**通讯和材料请求** 应发送至Wanli Ouyang或Han-Sen Zhong。

**同行评审信息** *Nature* 感谢YongKeun Park和其他匿名审稿人对本工作同行评审的贡献。

**转载和许可信息** 可在 http://www.nature.com/reprints 获取。

## 扩展数据图说明

**扩展数据图1 | 视锥引导的校准设计。** 我们利用3D视觉中的视锥进行校准引导，因为它表示透视观看体积并描述可见3D空间的方向和范围。当观察到精确对齐时完成校准，标志是线条显得最暗最粗，表明眼球位置与光场空间中的对应点对齐。

**扩展数据图2 | 我们光场设置的详细眼球几何。** **a**，眼相机与光场坐标系之间的几何关系，屏幕中心 $O$ 为原点。眼相机系统的z轴指向 $P_e$，其x轴平行于光场系统的xOy平面。**b**，基于a构建光场数据集的几何图示。在恒定瞳距下，眼睛位置由它们连接线的中点唯一确定。使用极坐标系来建模自然观看配置，形成截球锥点云。

**扩展数据图3 | EyeReal的物理可解释性和可视化。** **a**, **b**，EyeReal基于物理的损失函数的消融研究。a显示了每个损失分量的贡献。误差条表示标准差。b可视化了应用（w/）和不应用（w/o）$\mathcal{L}_{lowfreq}$ 的相位图案。**c**，计算的分层相位图案的可视化。结果揭示了清晰的层分离，每层集中来自其周围深度邻域的深度信息。

**扩展数据图4 | EyeReal在额外计算机渲染场景上的评估。** **a**，具有重叠茎的室内榕树的自动立体结果。**b**，具有分层扶手的古董椅的自动立体结果。

**扩展数据图5 | EyeReal在额外真实世界捕获场景上的评估。** **a**，儿童房间中电脑桌以及摆满鲜艳儿童书籍的书架的自动立体结果⁵⁶。**b**，停在户外街道上的卡车的自动立体结果⁵⁷。**c**，餐桌上的玩具推土机以及纹理复杂的餐垫的自动立体结果⁵⁸。**d**，散落着彩色教育玩具和家具的房间地板的自动立体结果⁵⁶。

**扩展数据图6 | EyeReal在大规模真实世界捕获场景上的评估。** **a**, **b**，上海两个标志性地标武康大楼和中国美术馆的自动立体结果。

**扩展数据图7 | 自动立体显示原型的物理设备。** 白光源是封装在设备内的LED阵列，正交偏振膜应用于LCD面板堆叠中顶部屏幕前面和底部屏幕背面。

---

**开放获取** 本文根据Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License许可，允许任何非商业性共享、分发和在任何媒介或格式中复制，只要您给予原作者和来源适当的信用，提供Creative Commons许可的链接，并表明您是否修改了许可材料。您无权根据本许可共享从本文或部分内容衍生的改编材料。本文中的图像或其他第三方材料包含在文章的Creative Commons许可中，除非在材料的信用行中另有说明。如果材料未包含在文章的Creative Commons许可中，并且您的预期用途不被法定法规允许或超出允许用途，您需要直接从版权持有人处获得许可。要查看本许可的副本，请访问 http://creativecommons.org/licenses/by-nc-nd/4.0/。

© 作者 2025
:::