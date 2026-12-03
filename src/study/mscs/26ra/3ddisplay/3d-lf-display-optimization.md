---
title: "Systematic characterization and optimization of 3D light field displays"
icon: note-sticky
---

::: details Chinese Translation
# 3D光场显示的系统表征与优化

**HEKUN HUANG AND HONG HUA\***

亚利桑那大学光学科学学院3D可视化与成像系统实验室
美国亚利桑那州图森市东大学大道1630号，85721
\*hhua@optics.arizona.edu

## 摘要

传统立体显示（stereoscopic display）的一个关键问题是众所周知的聚散-调节冲突（vergence-accommodation conflict, VAC）问题，其原因在于无法为3D场景渲染正确的聚焦线索（focus cues）。近年来，研究者探索了多种光场显示（light field display）方法，通过对3D场景在不同深度处的投影或从不同眼位观察到的3D场景 apparent 发出的光线方向进行采样，来重建真实的3D场景。这些方法有可能渲染正确或近乎正确的聚焦线索，从而解决聚散-调节冲突问题。本文描述了一个用于建模现有光场显示方法成像过程的广义框架（generalized framework），并提出了一种系统化方法来模拟和表征光场显示所渲染的视网膜图像（retinal image）和调节响应（accommodation response）。我们进一步利用该框架研究最优3D光场显示设计的权衡关系（trade-offs）和设计准则（guidelines）。我们的方法基于定量评估光场显示感知视网膜图像的调制传递函数（modulation transfer function, MTF），并考虑了人类视觉系统（human visual system, HVS）的眼部因素（ocular factors）。

© 2017 美国光学学会（Optical Society of America）

**OCIS代码**：(120.2040) 显示器；(330.4060) 视觉建模；(330.7322) 视觉光学，调节。

## 参考文献与链接

1. J. P. Wann, S. Rushton, and M. Mon-Williams, "Natural problems for stereoscopic depth perception in virtual environments," Vision Res. 35(19), 2731–2736 (1995).
2. D. M. Hoffman, A. R. Girshick, K. Akeley, and M. S. Banks, "Vergence-accommodation conflicts hinder visual performance and cause visual fatigue," J. Vis. 8(3), 1–30 (2008).
3. S. J. Watt, K. Akeley, M. O. Ernst, and M. S. Banks, "Focus cues affect perceived depth," J. Vis. 5(10), 834–862 (2005).
4. M. Mon-Williams, J. P. Warm, and S. Rushton, "Binocular vision in a virtual world: visual deficits following the wearing of a head-mounted display," Ophthalmic Physiol. Opt. 13(4), 387–391 (1993).
5. J. F. Heanue, M. C. Bashaw, and L. Hesselink, "Volume holographic storage and retrieval of digital data," Science 265(5173), 749–752 (1994).
6. G. E. Favalora, J. Napoli, D. M. Hall, R. K. Dorval, M. G. Giovinco, M. J. Richmond, and W. S. Chun, "100 million-voxel volumetric display," Proc. SPIE 4712, 300–312 (2002).
7. G. E. Favalora, "Volumetric 3D displays and application infrastructure," Computer 38(8), 37–44 (2005).
8. K. Akeley, S. J. Watt, A. R. Girshick, and M. S. Banks, "A stereo display prototype with multiple focal distances," ACM Trans. Graph. 23(3), 804–813 (2004).
9. S. Liu and H. Hua, "A systematic method for designing depth-fused multi-focal plane three-dimensional displays," Opt. Express 18(11), 11562–11573 (2010).
10. X. Hu and H. Hua, "Design and Assessment of a Depth-Fused Multi-Focal-Plane Display Prototype," J. Disp. Technol. 10(4), 308–316 (2014).
11. Y. Takaki and N. Nago, "Multi-projection of lenticular displays to construct a 256-view super multi-view display," Opt. Express 18(9), 8824–8835 (2010).
12. Y. Kajiki, H. Yoshikawa, and T. Honda, "Hologram-like video images by 45-view stereoscopic display," Proc. SPIE 3012, 154–166 (1997).
13. Y. Takaki, "High-density directional display for generating natural three-dimensional images," Proc. IEEE 94(3), 654–663 (2006).
14. J. H. Lee, J. Park, D. Nam, S. Y. Choi, D. S. Park, and C. Y. Kim, "Optimal projector configuration design for 300-Mpixel multi-projection 3D display," Opt. Express 21(22), 26820–26835 (2013).
15. A. Jones, I. McDowall, H. Yamada, M. Bolas, and P. Debevec, "Rendering for an interactive 360° light field display," ACM Trans. Graph. 26(3), 40 (2007).
16. H. Arimoto and B. Javidi, "Integral three-dimensional imaging with digital reconstruction," Opt. Lett. 26(3), 157–159 (2001).
17. H. Hua and B. Javidi, "A 3D integral imaging optical see-through head-mounted display," Opt. Express 22(11), 13484–13491 (2014).
18. W. Song, Y. Wang, D. Cheng, and Y. Liu, "Light field head-mounted display with correct focus cue using micro structure array," Chin. Opt. Lett. 12(6), 060010 (2014).
19. W. Gordon, D. Lanman, M. Hirsch, and R. Raskar, "Tensor displays: compressive light field synthesis using multilayer displays with directional backlighting," ACM Trans. Graph. 31, 80 (2012).
20. A. Maimone, D. Lanman, K. Rathinavel, K. Keller, D. Luebke, and H. Fuchs, "Pinlight displays: wide field of view augmented reality eyeglasses using defocused point light sources," ACM Trans. Graph. 33(4), 89 (2014).
21. Y. Kim, J. Kim, K. Hong, H. K. Yang, J. Jung, H. Choi, S. Min, J. Seo, J. Hwang, and B. Lee, "Accommodative Response of Integral Imaging in Near Distance," J. Disp. Technol. 8(2), 70–78 (2012).
22. S. K. Kim, D. W. Kim, Y. M. Kwon, and J. Y. Son, "Evaluation of the monocular depth cue in 3D displays," Opt. Express 16(26), 21415–21422 (2008).
23. A. Stern, Y. Yitzhaky, and B. Javidi, "Perceivable light fields: Matching the requirements between the human visual system and autostereoscopic 3D displays," Proc. IEEE 102(10), 1571–1587 (2014).
24. G. Lippmann, "Epreuves reversibles donnant la sensation du relief," J. Phys. (Paris) 7, 821–825 (1908).
25. J. Schwiegerling, *Field Guide to Visual and Ophthalmic Optics* (SPIE, 2004).
26. https://optics.synopsys.com/
27. J. E. Greivenkamp, J. Schwiegerling, J. M. Miller, and M. D. Mellinger, "Visual acuity modeling using optical raytracing of schematic eyes," Am. J. Ophthalmol. 120(2), 227–240 (1995).
28. D. G. Green and F. W. Campbell, "Effect of focus on the visual response to a sinusoidally modulated spatial stimulus," J. Opt. Soc. Am. A 55(9), 1154–1157 (1965).
29. J. S. Jang and B. Javidi, "Improvement of viewing angle in integral imaging by use of moving lenslet arrays with low fill factor," Appl. Opt. 42(11), 1996–2002 (2003).
30. C. Jang, K. Hong, J. Yeom, and B. Lee, "See-through integral imaging display using a resolution and fill factor enhanced lens-array holographic optical element," Opt. Express 22(23), 27958–27967 (2014).

## 1. 引言

传统立体三维显示（stereoscopic three-dimensional display, S3D）通过一对二维（2D）透视图像（每只眼睛一幅）来刺激对3D空间和形状的感知，这些图像包含双眼视差（binocular disparity）以及从两个略有不同的观察位置看到的3D场景的其他图像深度线索（pictorial depth cues）。尽管它们可以产生引人注目的深度感知，但S3D型显示由于无法为3D场景渲染正确的聚焦线索（包括调节和视网膜模糊效应），因而受到众所周知的聚散-调节冲突（VAC）问题的困扰[1,2]。眼调节（eye accommodation）是指眼睛的聚焦动作，睫状肌（ciliary muscles）收缩或松弛以改变晶状体（crystalline lens）的屈光力，从而对给定深度的注视对象获得并保持视网膜图像的清晰度。视网膜图像模糊效应（retinal image blur effect）是指与眼调节变化相关的现象，即远离眼睛调节距离的物体由于眼睛有限的景深（depth-of-field, DOF）而在视网膜图像中显得模糊。传统S3D显示无法渲染正确的视网膜模糊效应并刺激自然的眼调节响应，这导致多种线索冲突，并被认为是观看S3D显示时各种视觉伪影（visual artifacts）的关键 contributing 因素之一，例如深度感知失真[3]和视觉不适[4]。近年来，多种有可能解决VAC问题的显示方法已被演示，包括全息显示（holographic displays）[5]、体显示（volumetric displays）[6,7]、多焦平面显示（multi-focal plane displays）[8–10]和光场显示（light field displays）[11–20]。在这些不同方法中，光场显示方法被认为是最有前景的3D显示技术之一。

如图1所示，光场3D（LF-3D）显示（在某些情况下称为超多视图（super multi-view, SMV）显示）通过再现物体上每个点 apparent 发出的光线的方向采样来渲染3D物体（例如立方体）的感知，使得通过每个瞳孔可观察到多个光线采样。对应于光线角度采样的光强度被各向异性地调制，以重建一个3D场景，使其近似于观看自然3D场景的视觉效果。每个方向采样代表从略微不同位置观看物体时的细微差异，因此被视为物体的一个元素视图（elemental view）。为了使眼睛能够在3D物体的深度处调节，而不是在光线实际起源的光源处调节，真正的LF-3D显示要求通过每个瞳孔看到多个不同的元素视图，并且它们积分叠加形成对物体的感知。当眼睛在给定深度（例如立方体的蓝色角）处调节时， apparent 从相同深度的点发出的方向光线采样自然地在视网膜上形成锐聚焦图像，而其他深度处（例如红色和绿色角）的点的光线则形成随其对应深度变化的视网膜模糊效应。因此，LF-3D显示有可能为3D场景渲染正确或近乎正确的聚焦线索，并解决VAC问题。此外，它还可能渲染正确的运动视差（motion parallax），即由眼瞳位置变化引起的视网膜图像变化，从而进一步改善3D感知。传统的双视图S3D显示缺乏渲染运动视差的能力，因为当眼睛在各自的观看窗口内移动时，视网膜图像保持不变。

**图1.** 光场显示的示意图，该显示再现给定位置物体 apparent 发出的方向光线。

尽管多个研究团队已经展示了LF-3D显示在解决VAC问题方面的巨大潜力，但在工程化LF-3D显示的过程中，对许多基本问题的系统研究却很少，包括：(1) 量化LF-3D显示所渲染聚焦线索准确度的方法；(2) LF-3D显示渲染正确或近乎正确聚焦线索的阈值要求；(3) 同时提供正确调节线索和高图像质量的LF-3D显示的最优配置。一些开创性工作试图解决其中部分问题。Takaki建议方向光线束的角度间隔需要约为0.2°~0.4°，以便每只眼睛有超过两个视图采样并刺激调节响应，其中眼睛预期聚焦在渲染深度而不是2D屏幕上[13]。但如果满足这样的视图密度，所渲染的聚焦线索会有多准确仍不清楚。Kim等人通过实验测量了观看真实物体和通过积分成像（integral imaging, InI）渲染的数字3D物体时的调节响应，并表明71名参与者中超过73%能够调节在渲染物体的深度而不是显示屏上[21]。Kim等人捕获了不同3D显示的点扩散函数（point spread function, PSF），并基于其PSF测量评估了这些显示的DOF和单眼聚焦线索[22]。Stern等人试图将主要的感知和人类视觉系统要求与分析工具相结合，建立一个分析框架，用于建立可感知光场并确定显示设备规格[23]。然而，总体而言，一个关键差距是缺乏一种系统方法来量化聚焦线索渲染准确度与每瞳孔区域采样数之间的关系，以及对视图数与视网膜图像质量之间权衡关系的系统研究。

在本文中，我们提出了一种系统化方法，全面解决LF-3D显示设计中的上述三个基本问题。通过提取现有LF-3D方法的共同特征，我们提出了一个广义框架来建模其成像过程（第2节），在此基础上，我们提出了一种系统化方法来模拟和表征LF-3D显示所感知的视网膜图像质量（第3节）和调节响应（第4节），同时考虑眼部因素和显示因素。我们进一步利用该框架研究LF-3D显示设计的最优视图采样策略，以在调节线索准确度和视网膜图像质量之间取得平衡（第5节）。我们的方法基于定量评估光场显示感知视网膜图像的调制传递函数（MTF）。我们没有进行基于观察者的客观测量，而是采用了一个示意眼模型（schematic eye model），该模型考虑了大多数眼部因素，如瞳孔大小、眼像差（eye aberrations）、衍射（diffraction）和调节。基于光场图像的MTF和人类视觉系统的DOF，我们确定了不同观看条件和系统设置下的视网膜图像质量和调节响应，并进一步确定了工程化LF-3D显示的最优视图采样准则。值得一提的是，这些方法和结果通常适用于新兴的头戴式LF-3D显示和更成熟的免眼镜直视型LF-3D显示。

## 2. 光场显示的广义模型与成像过程

研究者已经探索了多种实现LF-3D显示的方法，包括SMV显示[11–15]、基于积分成像（InI）的显示[16–18]以及计算多层光场显示（computational multi-layer light field displays）[19,20]。类似于光场采集的相机阵列方法，SMV显示通常采用2D显示器阵列，每个显示器从给定视点渲染3D场景的一个元素视图，以产生场景 apparent 发出的光线的密集采样。例如，Lee等人通过使用304台投影仪 arranged 在19×16阵列中，水平视差间隔约为0.17°，演示了100英寸、300兆像素、仅水平视差的 light field 显示系统的构建[14]。替代地，类似的 light field 显示可以以时间复用（time-multiplexed）方式实现，而不是使用显示器阵列。Jones等人通过单个高速投影仪将光场图案投影到快速旋转的各向异性反射表面上，演示了360°水平视差 light field 显示系统[15]。然而，大多数基于SMV类方法的现有系统仅渲染光场的水平视差，因为如果考虑垂直视差，复杂性将大大增加。基于InI的显示利用与Lippmann于1908年发明的集成摄影（integral photography）技术相同的原理[24]，通常由显示面板和2D阵列组成，该阵列可以是微透镜阵列（micro-lens array, MLA）[16,17]或孔径阵列（aperture array）[18]。2D阵列对3D场景的方向光线进行角度采样，而显示器渲染一组2D元素图像（elemental images），每幅图像通过每个MLA或孔径代表3D场景的不同透视。元素图像中对应像素发出的锥形光线束相交并积分创建3D场景的感知，该场景似乎发出光并占据3D空间。使用2D阵列的基于InI的显示允许重建具有水平和垂直方向全视差信息的3D形状。计算多层显示是一类相对较新、新兴的LF-3D显示方法，通过多层像素阵列对方向光线进行采样。它通常采用由背光（backlight）照射的一堆光衰减层（light-attenuating layers）[19]。3D场景的光场被计算分解为若干掩模（masks），代表每个光衰减层的透射率。从背光进入眼睛的每条光线的强度值是光线相交处衰减层像素值的乘积。计算多层显示以乘法方式工作，并以类似于基于InI的显示的方式，对3D场景 apparent 发出的光线方向进行角度采样，从而近似场景的光场。Pinlight显示由空间光调制器（spatial light modulator, SLM）和点光源阵列（即pinlights）组成，也可以被视为计算多层显示，其中紧邻背光的光衰减层被针孔阵列或点源阵列取代[20]。

尽管上述实现LF-3D显示的各种方法看起来彼此差异很大，但它们都具有再现3D物体 apparent 发出的方向光线的共同特征，无论是在水平方向还是同时在水平和垂直方向。不失一般性，我们因此将LF-3D显示的成像过程简化为一个广义模型，该模型改编自著名的4-D光场函数 $L(s, t, u, v)$，用于表示光线辐射度作为位置 $(s, t)$ 和方向 $(u, v)$ 的函数。如图2(a)所示，广义模型可分为两个子部分：光场引擎（light field engine，蓝色框）和眼模型（eye model，红色框）。

**图2.** 光场3D显示的广义示意模型，以及当眼睛的调节距离 $A$ (a) 等于、(b) 大于或 (c) 小于重建点深度时，重建点的视网膜响应示意图。(d) 眼模型入射光瞳和元素视图在观看窗口上的足迹（footprints）的示意图。

光场引擎至少由渲染平面（rendering plane）、调制平面（modulation plane）、中心深度平面（central depth plane, CDP）、重建平面（reconstruction plane）和观看窗口（viewing window）组成。渲染平面是显示元素图像的地方，可以被视为定义光场函数位置信息的源。它是对SMV系统中显示器阵列[11–15]、或基于InI的显示中单个物理显示器[16]或其通过目镜（eyepiece）的虚像[17,18]在空间上划分为多个区域、或计算多层显示中最靠近背光的调制层[19]、或pinlight显示中的点源阵列[20]的抽象表示。元素图像作为空间非相干物体（spatially-incoherent objects）起作用，每个代表3D场景的独特透视。调制平面是产生光线方向采样的地方，可以被视为定义光场函数方向信息的组件。它是对上述不同LF-3D显示方法中光学阵列[11–15]、透镜let阵列[16,17]、孔径阵列[18]或SLM[19,20]的抽象表示。在SMV和基于InI的LF-3D显示中，调制平面由光学元件阵列（例如透镜或孔径）组成，每个光学元件对应渲染平面上的一个元素图像，并创建3D场景的一个方向采样。在计算多层型显示中，调制平面上的每个像素可以被视为一个元素，并定义一个方向光线采样。中心深度平面（CDP）被视为参考平面，其中由渲染平面上的点源产生的光线在通过调制平面传播后汇聚。它通常指渲染平面通过调制平面的光学共轭（optical conjugate）。通常，在该处可以获得重建3D场景的最高空间分辨率。在上述三种LF-3D显示方法中，SMV和基于InI的显示在系统中都具有明确定义的CDP。然而，计算多层光场方法在其系统构造中不一定具有清晰的光学共轭平面。为了考虑波传播通过像素结构层的衍射效应，我们可以将位于SLM堆叠最后表面处的平面视为其参考平面。重建平面表示要通过LF-3D显示渲染3D点 $P$ 的深度位置。其位置明显随所关注的3D点而变化。除非重建场景的深度与CDP的深度重合，否则通常重建物体的空间分辨率将比CDP上的有所降低。光场引擎的最后一个组件是观看窗口，它定义了观察者观察重建3D场景的区域。在头戴式显示中通常称为系统的眼盒（eye box），在免眼镜直视型显示中称为观看区（viewing zone）。从渲染平面上的像素发出的光线束通过调制平面传播，并在观看窗口上投影一个足迹，其形状类似于调制平面上对应调制元件的几何排列。

另一方面，模拟人类视觉系统光学特性的眼模型被小心放置，使其入射光瞳与光场引擎的观看窗口位置匹配。我们进一步假设眼模型的入射光瞳面积不大于观看窗口面积，从而确定在视网膜上成像的元素图像或视图的总数。为了更好地评估眼睛观看LF-3D显示时的响应，需要一个能够根据眼睛调节状态调整其光学特性的示意眼模型。

渲染平面上的每个像素被视为一个元素点源，并发出一个锥形光线束，通过调制平面上的一个元件传播。如图2(a)所示，为了重建3D点 $P$ 的光场，位于不同元素图像上的所选像素发出的光线被调制平面上对应的元件引导，使得它们在3D重建位置（即重建平面）相交。然后，眼模型预期将来自不同像素的积分光线束感知为好像它们是由位于重建点处的源发出的。眼模型的调节状态对所得视网膜图像起着关键作用。当眼睛在重建点的深度处调节时，这些空间分离像素的视网膜图像将彼此重叠，形成重建点的聚焦图像，如图2(a)所示。否则，各个像素的视网膜图像将彼此空间位移，如图2(b)和2(c)所示，并积分创建视网膜模糊，模糊程度随重建深度与眼调节深度之间的差异而变化。换句话说，眼模型的调节状态不仅会改变所感知的单个元素像素的视网膜图像，还会改变它们之间的位移。在这种情况下，重建点的整体视网膜图像应被视为具有相应位移的各个元素像素视网膜图像的积分。当眼睛在不同深度处调节时，视网膜图像质量显然会变化，并且对重建深度的所得眼调节响应取决于显示所渲染的聚焦线索。

基于上述光场重建原理，我们可以通过其归一化累积点扩散函数（PSF），$\text{PSF}_{\text{LF-Accu}}$，来表征重建光场的视网膜图像特性，假设非相干条件（几乎所有LF-3D显示都满足），对全部元素像素的视网膜图像PSF（$\text{PSF}_c$）进行积分。为了方便从观察者角度表征LF-3D显示的成像特性和眼调节响应，将观看窗口的中心设为坐标系 $OXYZ$ 的原点，Z轴沿观看方向，OXY平面平行于观看窗口。CDP相对于眼睛的深度记为 $Z_{\text{CDP}}$，眼调节状态的深度记为 $A$。任意重建点 $P$ 的坐标定义为 $P(x,y,z)$，而其深度更方便地由其从CDP的轴向位移 $\Delta z$ 定义。正 $\Delta z$ 表示重建点比CDP离观察者更远。我们进一步为视网膜图像平面定义参考系 $O'X'Y'$，原点 $O'$ 位于距离 $Z_{\text{eye}}$ 处，$Z_{\text{eye}}$ 是从视网膜平面到眼瞳的有效距离。

LF-3D显示的视图采样特性由视图密度（view density）$\sigma_{\text{view}}$ 表征，定义为眼睛入射光瞳上单位面积的视图数。进入眼瞳的元素视图总数可以通过检查眼瞳内 encircled 的元素视图数来确定，并可显式表达为

$$
N_{\text{view}} = \frac{\pi \sigma_{\text{view}} D^2}{4}, \tag{1}
$$

其中 $D$ 是眼睛的入射光瞳直径（entrance pupil diameter, EPD）。例如，假设3 mm的EPD，视图密度 $0.142\,\text{mm}^{-2}$ 对应整个眼瞳上仅一个视图，而密度 $1.274\,\text{mm}^{-2}$ 对应眼瞳上9个视图采样。

单个视图在观看窗口上投影的足迹以及所有元素视图在观看窗口上的分布取决于调制平面上调制元件的形状和排列，如图2(d)所示。为简单起见，我们假设元素视图以矩形阵列均匀分布在眼瞳上，对称于光轴（z轴），并且它们的足迹是完全圆形的。在这种假设下，观看窗口上两个相邻元素视图之间的横向位移 $\Delta d_x$ 和 $\Delta d_y$ 分别沿x和y方向，由下式给出：

$$
\Delta d_x = \Delta d_y = \frac{1}{\sqrt{\pi \sigma_{\text{view}}}}. \tag{2}
$$

元素视图在观看窗口上投影的足迹大小由其径向距离 $R_{\text{fp}}$ 表征，给定为

$$
R_{\text{fp}} = a \frac{1}{\sqrt{\pi \sigma_{\text{view}}}}, \tag{3}
$$

其中 $a$ 是0到1之间的标量因子，定义每个元素视图的填充因子（fill factor）。填充因子为1表示每个元素视图的足迹与元素视图的间距相同，而填充因子小于1表示每个元素视图的足迹小于视图间距。

基于上述模型，视图密度大于 $0.142\,\text{mm}^{-2}$ 的LF-3D显示的元素视图通常欠填充（under-fills）3 mm眼瞳，允许同时感知多于一个视图。为方便起见，我们假设进入眼瞳的视图数是从Eq. (1)四舍五入的整数，以便可以感知完整的元素视图集。所感知光场在视网膜上的累积PSF，$\text{PSF}_{\text{LF-Accu}}$，因此可以表达为

$$
\text{PSF}_{\text{LF-Accu}}(x', y') = \frac{\sum_{m=1}^{M}\sum_{n=1}^{N}\sum_{k=1}^{K} L(m,n) w(\lambda_k) s(dc_{xm}, dc_{yn}) \text{PSF}_{Cmnk}(x', y')}{\sum_{m=1}^{M}\sum_{n=1}^{N}\sum_{k=1}^{K} L(m,n) w(\lambda_k) s(dc_{xm}, dc_{yn})}, \tag{4}
$$

其中 $M$ 和 $N$ 分别是沿X和Y方向进入眼瞳的元素视图总数；$K$ 是采样波长数，$\text{PSF}_{Cmnk}$ 是给定元素视图（索引为 $(m,n)$）在给定波长 $\lambda_k$ 下的视网膜PSF。在LF-3D显示中，不同元素视图对累积视网膜图像的权重可能略有变化，以再现从略微不同位置观看物体时的细微亮度差异。因此，我们引入 $L$，可视为眼睛从重建点接收到的索引为 $(m,n)$ 的元素视图的归一化亮度值，以考虑不同元素视图对累积PSF的权重。$w$ 是应用于第 $k$ 个采样波长 $\lambda_k$ 的元素视图视网膜PSF的加权函数，考虑人类视觉系统对不同照明源的相对亮度响应；$s$ 是应用于给定元素视图（索引为 $(m,n)$）PSF的另一个加权函数，取决于其在眼瞳上的入射位置 $(dc_{xm}, dc_{yn})$，以考虑视网膜上感光细胞的方向敏感性，即Stiles-Crawford效应[25]。对于索引为 $(m,n)$ 的元素视图，其在眼瞳上的入射位置 $(dc_{xm}, dc_{yn})$ 由下式给出：

$$
dc_{xm} = \frac{(2m - 1 - M)}{2}\Delta d_x, \quad dc_{yn} = \frac{(2n - 1 - N)}{2}\Delta d_y. \tag{5}
$$

通过组合模型的单个元素视图的单色、相干视网膜PSF（$\text{PSF}_c$）的精确形式取决于所采用的光场引擎和眼模型，最好通过数值计算。假设光场引擎是衍射受限（diffraction-limited，无像差）且平移不变的（shift-invariant），单个元素视图的视网膜PSF可以建模为

$$
\begin{aligned}
\text{PSF}_C(x', y') = \Bigg| \iint_{-\infty}^{\infty} & \exp\left[j\frac{\pi}{\lambda}(\Delta x_c'^2 + \Delta y_c'^2)\right] \exp\left[-j\frac{\pi}{\lambda}\frac{(x'^2 + y'^2)}{z_{\text{CDP}} + \Delta z}\right] \\
& \cdot P_{\text{eye}}(x', y') \exp\left[j\frac{2\pi}{\lambda}(x'\Delta x_c' + y'\Delta y_c')\right] \\
& \cdot \exp\left[-j\frac{\pi}{\lambda}\frac{(x'^2 + y'^2)}{z_{\text{eye}}}\right] \exp\left[jW_{\text{eye}}(x', y')\right] \\
& \cdot \exp\left[j\frac{\pi}{\lambda}(x'^2 + y'^2)\left(\frac{1}{z_{\text{CDP}} + \Delta z} + \frac{1}{z_{\text{eye}}} - \frac{1}{A}\right)\right] dx'dy' \Bigg|^2,
\end{aligned} \tag{6}
$$

其中 $\Delta x_c'$ 和 $\Delta y_c'$ 是给定重建点的元素视图在CDP上从z轴的横向位移，$P_{\text{eye}}$ 是每个元素视图在眼模型瞳孔上的足迹，$W_{\text{eye}}$ 是代表所采用眼模型中在瞳孔处测量的像差量的波前函数（wavefront function），它可能因模型而异，并受调节状态或EPD等各种眼部因素的影响。遵循与Eqs. (2)和(3)相同的视图分布假设，轴上重建目标点的 $\Delta x_c'$、$\Delta y_c'$ 以及索引为 $(m,n)$ 的元素视图的 $P_{\text{eye}}$ 可以分别由Eqs. (7)和(8)进一步表达为：

$$
\Delta x_{cm}' = \frac{dc_{xm} z_{\text{CDP}}}{z_{\text{CDP}} + \Delta z}, \quad \Delta y_{cn}' = \frac{dc_{yn} z_{\text{CDP}}}{z_{\text{CDP}} + \Delta z}, \tag{7}
$$

$$
P_{\text{eye},n}(x,y) = \text{circ}\left(\frac{\sqrt{(x - dc_{xm})^2 + (y - dc_{yn})^2}}{R_{\text{fp}}}\right), \tag{8}
$$

其中 $\text{circ}$ 是作为二元子孔径窗口（binary sub-aperture window）的圆函数。$P_{\text{eye}}$ 有助于定义每个元素视图在眼模型入射光瞳处的入射位置，从而确定眼模型的哪个子部分将与对应元素视图相互作用，并改变其相应 $\text{PSF}_c$ 的形式（由Eq. (6)计算）。

基于上述成像过程，所感知光场在视网膜上的MTF，表征为视网膜图像的对比度调制与显示器上渲染的正弦物体对比度调制之比，可以通过对Eq. (4)应用傅里叶变换获得，表达为

$$
\text{MTF}_{\text{LF-Accu}}(\xi', \eta') = \frac{\left|\iint_{-\infty}^{\infty} \text{PSF}_{\text{LF-Accu}}(x', y') \exp[-j2\pi(\xi' x' + \eta' y')] dx'dy'\right|}{\iint_{-\infty}^{\infty} \text{PSF}_{\text{LF-Accu}}(x', y') dx'dy'}, \tag{9}
$$

其中 $\xi'$ 和 $\eta'$ 分别是沿x'和y'方向在视网膜上测量的空间频率。

值得指出的是，由Eqs. (4)和(9)分别计算的所感知光场在视网膜上的累积PSF和MTF（$\text{PSF}_{\text{LF-Accu}}$ 和 $\text{MTF}_{\text{LF-Accu}}$）仅取决于CDP位置（$Z_{\text{CDP}}$）、光场采样的视图密度（$\sigma_{\text{view}}$）、每个元素视图的填充因子（$a$）、重建深度从CDP的轴向位移（$\Delta z$）、眼瞳直径（$D$）、光源的光谱特性（$\lambda$）、眼调节状态（$A$）以及所采用眼模型的波前函数（$W_{\text{eye}}$）。渲染平面和调制平面的深度对视网膜图像没有影响，然而，调制平面上调制元件的数值孔径（numerical aperture, NA），$\text{NA}_{\text{mod}}$，需要与视图密度 $\sigma_{\text{view}}$ 或足迹大小 $R_{\text{fp}}$ 匹配，使得

$$
\text{NA}_{\text{mod}} = \frac{R_{\text{fp}}}{Z_{\text{CDP}}} = \frac{a}{Z_{\text{CDP}}\sqrt{\pi \sigma_{\text{view}}}}. \tag{10}
$$

总之，上述LF-3D显示的广义模型使我们能够量化观察者所感知的LF-3D显示的视网膜图像质量，评估眼睛是否会在3D重建深度处适当调节，量化观看LF-3D显示时所得聚焦线索的准确度，并研究关键系统设计参数（如视图密度和每个元素视图的填充因子）将如何影响观看LF-3D显示时的视网膜响应。

## 3. 表征光场显示的感知视网膜图像

Eq. (4)表明，眼睛观看LF-3D显示时的整体视网膜响应实际上是重建3D点的所有元素视图的加权PSF的积分，这表明由LF-3D显示重建的3D场景与自然3D场景、或传统显示器的2D场景（显示平面）之间存在根本差异。假设眼睛的调节深度 $A$ 与重建深度重合，本节将重点表征LF-3D显示的感知视网膜图像质量。

为了基于图2中的广义模型模拟和表征LF-3D显示的感知视网膜图像，我们在Code V® [26]中创建了一个多配置变焦系统（multi-configuration zoom system），其中每个配置代表由共享眼模型感知的一个元素视图的路径。为简单起见且不失一般性，光场引擎采用类似于[17]中描述的基于InI的方法实现。渲染平面由具有无限像素分辨率的基准显示器建模，调制平面假设为无像差MLA。每个MLA元件假设为圆形孔径。MLA的透镜间距和NA设置为匹配由Eqs. (2)和(10)给出的感兴趣的视图密度和填充因子。模型中的微显示器设置了五个波长：470 nm、510 nm、555 nm、610 nm、650 nm，以模拟全彩LF-3D显示，其相对权重根据人眼明视觉响应曲线（photopic response curve）[25]设置，以反映Eq. (4)中的多色响应。通过这种简化的光场引擎构造，CDP是微显示器的光学共轭，通过透镜let的每个元素视图的PSF被简化为衍射受限。LF-3D显示的重建3D目标也假设在z轴上或附近。此外，需要一个能够根据眼睛调节状态改变其光学特性的示意眼模型来完成感知视网膜图像评估模型。几种示意眼模型已广泛用于视觉和眼科光学领域，以预测涉及人类观察者的光学系统的性能[25, 27]。在各种眼模型中，选择了Arizona眼模型，该模型设计用于匹配轴上和离轴视场的临床像差水平，并提供了通过改变晶状体形状和折射率来改变眼睛调节距离 $A$ 的能力[25]。Arizona眼模型的参数和尺寸已被选择为与人群平均数据一致，以便从此类模型得出的结论可以应用于大多数潜在观看者。眼模型光学元件集成到Code V中的多配置变焦系统中。眼模型的入射光瞳设置在距离光场引擎CDP 1屈光度（1 m）处。眼睛的调节距离（决定示意眼中透镜形状、圆锥常数和表面折射率）可以根据需要变化。我们将眼模型的入射光瞳直径设置为3 mm，这对应于观看亮度约200 cd/m²的典型显示器时的平均瞳孔大小。为了考虑Stiles-Crawford效应[25]，选择振幅透射系数为 $\beta = -0.116\,\text{mm}^{-2}$ 的高斯切趾滤波器（Gaussian apodization filter）作为Eq. (4)中的加权函数 $s$。因此，通过眼瞳中心部分的元素视图对累积PSF的贡献将大于通过眼瞳边缘的视图。

基于上述设置，对于给定的显示配置，确定重建点的深度、眼睛的调节状态以及渲染平面上用于重建感兴趣点的元素视图的像素位置。由Eq. (6)给出的每个元素视图的视网膜PSF可以使用CODE V独立模拟，并且由Eq. (4)给出的此类重建点的视网膜图像的累积PSF通过积分通过眼瞳的所有元素视图的视网膜PSF获得，并且使用Eq. (9)计算相应LF-3D显示的MTF。

我们首先研究LF-3D显示的空间分辨率如何受视图密度和重建深度的影响。图3(a)绘制了对于位于CDP上的重建3D目标，不同视图密度（从 $0.142$ 到 $2.26\,\text{mm}^{-2}$，对应足迹间距从3 mm到0.75 mm）的视网膜图像的多色MTF作为空间频率的函数。在该模拟中，元素视图的填充因子设为1（即 $a=1$），眼模型的调节距离 $A$ 假设与CDP的深度重合。视图密度为 $0.142\,\text{mm}^{-2}$ 的MTF图等同于观看放置在与CDP相同深度的传统2D显示器时的MTF。显然，随着视图密度增加，由于元素视图小子孔径的衍射效应增强，在CDP深度处感知的光场重建MTF迅速下降。例如，在视图密度为 $2.26\,\text{mm}^{-2}$ 时，总共16个视图被积分以重建位于CDP上的3D点，并且视网膜图像的MTF在大约23 cycles/degree处降至零，这主要是由于调制元件小NA的衍射效应。

**图3.** (a) 对于位于CDP上的重建3D目标，不同视图密度（从0.142到2.26 mm⁻²）的光场显示视网膜图像的MTF图。(b) 对于位于距CDP四个不同深度（分别为0、0.3、0.6和0.9屈光度）的重建目标，视图密度为0.57 mm⁻²的光场显示视网膜图像的MTF图。(c) 位于距CDP四个不同深度的三种不同角分辨率（10、20和30 cycles/degree）的Snellen "E"系列的感知视网膜图像模拟。(d) 不同视图密度的光场显示截止频率作为距CDP深度位移的函数。

图3(b)绘制了对于位于距CDP四个不同深度（分别为0、0.3、0.6和0.9屈光度）的重建3D目标，视网膜图像的多色MTF作为空间频率的函数。所有位移均在CDP相对于眼睛的靠近侧。眼模型的调节距离 $A$ 变化以使其与重建目标的深度重合：分别为1、1.3、1.6和1.9屈光度。视图密度假设为 $0.57\,\text{mm}^{-2}$，填充因子为1，对应视图间距1.5 mm，这在眼瞳上产生总共4个视图。很明显，当重建点从CDP移开时，这种LF-3D显示的感知MTF迅速下降，这与空间分辨率的退化相关。通过为LF-3D显示的MTF设置最小阈值（例如图3(b)中红色虚线所示的0.1），可以确定不同深度处重建3D点的截止频率（cut-off frequencies），即极限空间分辨率。例如，在给定视图密度 $0.57\,\text{mm}^{-2}$ 和最小MTF阈值0.1的情况下，重建场景的截止频率在距CDP深度位移0、0.3、0.6和0.9屈光度时分别约为34、33、30和24 cycles/degree。图3(c)显示了通过将三种不同角分辨率（10、20和30 cycles/degree）的Snellen "E"系列与对应于图3(b)中MTF曲线的累积PSF进行卷积而模拟的感知视网膜图像。随着目标重建深度从CDP移开，可以清楚地观察到视网膜图像质量退化。

使用相同的MTF阈值0.1，图3(d)绘制了不同视图密度（从0.142到2.26 mm⁻²）的LF-3D显示截止频率作为距CDP的屈光度深度位移的函数。对于给定视图密度，截止频率通常随着深度位移增加而降低。随着视图密度增加，CDP上的截止频率（对应于最大可构建频率）由于元素视图小子孔径的衍射效应增强而迅速降低。另一方面，随着视图密度增加，由曲线斜率表征的空间分辨率退化对距CDP的深度位移变得不太敏感，这可以通过子孔径减小时每个元素视图的DOF增加来解释。当视图密度约为 $2.26\,\text{mm}^{-2}$ 或更大时，截止频率几乎与深度位移无关。

基于图3所示的结果，LF-3D显示的DOF可以定义为能够达到给定空间分辨率标准的深度范围。例如，以视图密度 $0.57\,\text{mm}^{-2}$ 构建的LF-3D显示的DOF约为±0.65屈光度，以达到35 cycles/degree的最小空间分辨率，而约为±1屈光度，以达到25 cycles/degree的最小空间分辨率。尽管较大的视图密度为相同的分辨率标准提供了更大的DOF，但它以CDP上较低的图像分辨率和较低的图像对比度为代价。较低的视图密度在CDP上提供更高的图像分辨率，但损害了DOF并可能带来更大的调节误差，这将在后面进一步讨论。

## 4. 表征3D光场显示的调节响应

LF-3D显示所渲染的聚焦线索可以由两个部分组成。第一部分是由元素视图光线 apparent 汇聚的重建深度所渲染的线索，即调节线索（accommodation cue）。另一部分是由感知视网膜图像渲染的模糊线索（blur cue），它刺激眼睛改变其调节响应以最大化视网膜图像清晰度。视网膜图像模糊是调节的唯一真正刺激，是用于实现调节响应可预测变化的视觉信息。光场重建假定生成元素视图使得调节线索被正确渲染。然而，实际调节响应受到LF-3D显示所渲染的实际视网膜图像模糊的影响，这可能驱动眼睛既不在CDP上也不在重建点深度处调节，而是在两者之间某处以平衡上述两个聚焦线索分量。观看者对LF-3D显示的实际调节响应与图像所渲染的调节线索之间的失配被认为是调节线索误差（accommodation cue error），这可能导致残余VAC问题。本节的主要目标之一是表征调节响应并量化LF-3D显示相对于关键系统参数所渲染的调节线索误差。

通常，视网膜图像的对比度梯度（contrast gradient）和对比度幅度（contrast magnitude）是驱动和稳定眼调节响应的关键因素。眼睛倾向于在聚焦过程中调整其调节以最大化这两个因素。通过Eq. (9)中的MTF，量化视网膜图像相对于眼调节状态的对比度幅度和梯度以及表征眼睛对LF-3D显示的调节响应变得相对直接。基于第3节中描述的相同设置，可以通过改变眼模型在感兴趣深度处的调节状态来表征LF-3D显示的视网膜图像特性和调节响应的变化。提供最大图像对比度和梯度的实际调节距离 $A_m$ 被定位，并被认为是眼睛可能调节的深度。由实际调节距离产生的图像对比度和梯度被认为是LF-3D显示所渲染的聚焦线索。

为了研究眼睛对LF-3D显示的调节响应，图4(a)至4(c)绘制了LF-3D显示视网膜图像的MTF作为眼调节偏移（eye accommodation shift）的函数，对于位于距CDP三个不同深度（屈光度位移分别为0、0.5和1屈光度）的重建目标。所有重建深度的位移均在CDP相对于眼睛的同一侧和靠近侧。每幅图绘制了对5个不同空间频率（从5到25 cycles per degree (cpd)，以5 cycles/degree递增）目标的响应。采样频率是根据图3(c)对截止频率的指导选择的。光场引擎的CDP设置为距眼睛1屈光度（1 m），视图密度为眼瞳上 $0.57\,\text{mm}^{-2}$，这对应于通过3 mm眼瞳区域的4个不同视图。图的横轴表示调节偏移（以屈光度为单位），定义为眼睛调节距离 $A$ 从相应重建目标深度的屈光度位移。负调节偏移表示眼睛调节距离向CDP方向偏移。纵轴是给定眼调节距离下视网膜图像的多色MTF值。黑色箭头标记了每个目标频率达到最大视网膜图像对比度的位置。作为比较，我们进一步检查了放置在距眼睛1、1.5和2屈光度处的真实目标的视网膜图像MTF曲线，作为眼调节距离的函数，频率范围相同。这些真实目标的深度对应于图4(a)-4(c)中重建平面的相同深度。使用了相同的眼模型。与图3(a)的唯一区别在于目标是真实目标，而不是由小NA的多个元素视图重建的。例如，图4(d)绘制了放置在CDP相同深度的真实目标的视网膜图像MTF曲线作为眼调节距离的函数。值得指出的是，眼睛对其它深度真实目标的调节响应与图4(d)所示的非常相似，为简洁起见省略。

当重建目标位于CDP上（$\Delta z = 0$ 屈光度）时，如图4(a)所示，可以观察到不同频率的MTF值在眼睛调节在重建深度时达到最大值，但随着调节偏移在重建平面两侧增加而逐渐减小。在整个模拟频率范围内，CDP上重建光场的视网膜图像的对比度梯度（主要驱动眼睛在适当深度处调节）低于图4(d)中自然目标的对比度梯度，但趋势相似。然而，在任何给定眼调节距离下，重建光场的图像对比度在所有频率下都明显低于自然目标，并且对比度退化在高频范围内更为突出。例如，25 cycles/degree频率的最大对比度对于重建目标约为0.2，而对于真实目标超过0.35。这种明显的图像对比度差异可以通过每个元素视图的NA远小于真实物体到眼瞳整体的NA所引起的衍射效应来解释。总体而言，图4(a)表明，由LF-3D显示在CDP上或附近重建的目标可以提供与自然目标相当的正确的聚焦线索。

然而，随着重建深度从CDP的位移显著增加，如图4(b)和4(c)所示，LF-3D显示所渲染的聚焦线索可能与渲染深度不一致。可以清楚地观察到，视网膜图像的对比度幅度和梯度都明显降低，特别是在10-20 cycles/degree频率范围内。此外，峰值响应偏离重建深度。相反，它们向CDP位置偏移，导致负调节偏移。例如，如图4(c)所示，距CDP 1屈光度位移时，对于5 cycles/degree的目标，对应于最大图像对比度的调节距离偏离重建深度多达约0.2屈光度，对于15 cycles/degree的目标超过0.05屈光度。这表明LF-3D显示为远离CDP的3D目标渲染的聚焦线索与其渲染深度相比具有显著误差，这限制了解决VAC问题的能力。

**图4.** (a)-(d) 不同空间频率（cpd代表cycles per degree）的调节响应曲线，重建平面位于 (a) $\Delta z = 0$ 屈光度，(b) $\Delta z = 0.5$ 屈光度，(c) $\Delta z = 1$ 屈光度，(d) 真实目标位于CDP上。(e)-(f) 不同空间频率的调节误差作为目标深度从CDP向眼睛的屈光度位移的函数，对于 (e) 由LF-3D显示重建的目标和 (f) 真实目标。

为了更好地说明LF-3D显示所渲染聚焦线索相对于重建深度的准确度，将实际调节距离 $A_m$ 与重建距离之间的轴向位移定义为调节误差（accommodation error）$\Delta A$。$A_m$ 对应于图4(a)-4(d)中黑色箭头标记的位置，是眼睛实际调节的深度，而重建距离是眼睛理论上应调节的深度。结合所得视网膜图像的对比度幅度和梯度，$\Delta A$ 提供了对给定显示配置是否能够提供准确和独特聚焦线索的客观测量。图4(e)绘制了调节误差作为重建目标从CDP的屈光度位移的函数，空间频率范围为5到25 cycles/degree。模拟中重建目标的深度从CDP向眼睛方向偏移高达3屈光度，以0.5屈光度递增，对应于距眼睛1到3.5屈光度的重建深度范围。当重建目标从CDP位移超过1屈光度时，模拟中使用的3D-LF显示配置无法重建高空间频率的目标，如图3中的截止频率所表明。因此，图4(e)仅绘制了给定频率在其相应可重建深度范围内的目标的调节误差。作为比较，图4(f)绘制了放置在相同屈光度深度的真实目标的调节误差。值得注意的是，所有空间频率的曲线彼此重叠，因为真实目标的误差可忽略不计。结果清楚地表明，对于LF-3D显示渲染的目标，随着距CDP屈光度位移的增加，调节误差显著增加，而真实目标的调节误差如预期一样可忽略不计。尽管图4(e)中的图仅考虑了重建目标从CDP的正屈光度位移（即从CDP向眼睛移动），我们预计从CDP的负位移（即远离眼睛移动）具有几乎对称的性能。

由于相对低频内容通常具有更好的图像对比度，光场系统的聚焦线索准确度和视网膜图像质量之间始终存在权衡。根据神经传递函数（neural transfer function, NSF），即有效神经图像对比度除以视网膜图像对比度作为空间频率的函数，人眼对10-15 cycles/degree左右的中频范围最敏感[28]。这也与图4(d)一致，其中中频范围的MTF曲线具有最大的梯度，将有效驱动眼睛调节响应朝向产生最大图像对比度的深度。因此，在下一节中，我们将针对中频范围研究如何通过优化LF-3D显示的系统参数来进一步减少调节误差。

## 5. 光场显示的最优视图采样

如第3节和第4节所讨论的，LF-3D显示的空间分辨率和显示所渲染聚焦线索的准确度不仅随3D场景重建深度的位移而变化很大，而且随显示设计的视图密度而变化。本节旨在研究LF-3D显示设计的最优视图采样。

LF-3D显示的调节线索源于多个元素视图在重建深度处的相交。因此，填充眼瞳的视图数或视图密度在影响LF-3D显示的空间分辨率和DOF以及显示所渲染聚焦线索的准确度以驱动适当的眼调节响应方面起着关键作用。在观看真实世界中不同深度的自然场景时，眼睛观察到从场景进入眼瞳的无限多个视图，这产生细微而准确的聚焦线索以驱动眼调节响应。自然地，在设计LF-3D显示时，我们采样要渲染的光场的视图数越多或视图密度越高，调节误差可能越小，因此调节线索可能越准确。然而，由于衍射效应，较高的视图密度可能导致整体空间分辨率较低。在调节线索和空间分辨率之间取得平衡非常重要，因此需要优化视图数或视图密度。

图5(a)和5(b)绘制了不同视图密度（从0.57到2.26 mm⁻²，对应子孔径直径从1.5 mm到0.75 mm，或跨眼瞳4到16个视图）的LF-3D显示的调节响应。元素视图的填充因子假设为1。显示的CDP固定为1屈光度（1 m），眼入射光瞳直径设为3 mm。图5(a)和5(b)的目标重建深度分别设置在CDP上和距CDP 1屈光度处，而两幅图均绘制了中频15 cycles/degree的MTF值。

**图5.** 不同视图密度的调节响应曲线，重建平面位于 (a) $\Delta z = 0$ 屈光度和 (b) $\Delta z = 1$ 屈光度。目标频率设为15 cycles/degree。

当重建目标位于CDP上（$\Delta z = 0$ 屈光度）时，如图5(a)所示，所有三个采样视图密度的MTF值在眼睛调节在重建深度时达到最大值。如预期，由于衍射效应增加，对比度幅度和梯度随着视图密度增加而明显降低。总体而言，所有采样视图密度都能提供足够的视网膜图像对比度和梯度以刺激正确的眼调节。然而，当目标重建深度距CDP位移1屈光度时，如图5(b)所示，对于低视图密度或少量视图的显示，观察到明显的调节误差。随着视图密度增加，调节误差明显减小。图像对比度的幅度和梯度随着视图密度增加仅略微退化。例如，在视图密度为 $0.57\,\text{mm}^{-2}$ 的显示配置中，对于在距CDP 1屈光度处渲染的目标，调节误差约为0.05屈光度。随着距CDP位移的增加，调节误差的幅度、图像对比度和对比度梯度急剧退化。在视图密度为 $1.27\,\text{mm}^{-2}$ 的显示配置中，对于在CDP上渲染的目标和在距CDP 1屈光度处渲染的目标，中频内容的调节误差几乎为零，而图像对比度的幅度和梯度略差于视图密度为 $0.57\,\text{mm}^{-2}$ 的显示配置。然而，当衍射效应占主导时，创建高视图密度的优势不再存在。例如，如图5所示，视图密度为 $2.26\,\text{mm}^{-2}$ 的显示配置对于位于CDP上和距CDP 1屈光度处的目标，导致的图像对比度和对比度梯度明显差于视图密度为 $1.27\,\text{mm}^{-2}$ 的配置。因此，这种显示所渲染的调节线索不一定以空间分辨率为代价得到改善。

图6(a)-6(c)分别绘制了调节误差、最大对比度幅度和视网膜图像最大对比度梯度作为重建深度从CDP的轴向位移的函数，对于不同视图密度从0.57到2.26 mm⁻²。在每幅图上，绘制了在四个不同深度（分别距CDP 0、0.33、0.67和1屈光度）渲染的目标的结果。图中的红色虚线代表观看理想真实目标的调节曲线。模拟设置与图5中的相同。该图中的结果可作为设计LF-3D显示系统时选择适当视图密度的一般准则。期望的是产生零调节误差并且沿大DOF具有高且恒定对比度内容的LF-3D显示系统。显然，这两个因素之间存在权衡。

**图6.** (a) 调节误差、(b) 最大对比度幅度和 (c) 最大对比度梯度随 $\Delta z$ 从0到1屈光度变化且视图密度变化的图。

上述所有模拟均假设元素视图的填充因子为1。实际上，Eq. (3)中定义的元素视图填充因子 $a$ 可能对感知光场图像产生显著影响。已有多种涉及调整有效填充因子的方法[29, 30]被提出以改善LF-3D显示系统的不同方面。改变填充因子将直接重新定义元素视图的有效工作NA（Eq. (10)），从而极大地影响积分光场图像。减小元素视图的填充因子被认为是一种简单直接的方法，可以提高调节线索的准确度，特别是对于低视图密度的系统，但代价是显示亮度降低和空间分辨率可能受损。

**图7.** 视图密度为 $0.57\,\text{mm}^{-2}$ 且填充因子从1到0.4不同的显示器的调节曲线，重建平面位于 (a) $\Delta z = 0$ 屈光度，(b) $\Delta z = 1$ 屈光度。目标频率设为15 cycles/degree。

为了研究调制元件填充因子的影响，我们通过减小调制平面上MLA每个透镜元件的有效孔径尺寸，同时通过固定变焦之间的偏心量来保持相同的透镜间距，略微修改了CodeV中的模型设置。图7(a)和7(b)显示了不同填充因子（从1到0.4）的显示配置的调节响应结果。显示的CDP固定为1屈光度（1 m），眼入射光瞳直径设为3 mm，视图密度设为 $0.57\,\text{mm}^{-2}$，因为在这种情况下，如图6所示，调节误差是明显的。图7(a)和7(b)的目标重建深度分别设置在CDP上和距CDP 1屈光度处，而两幅图均绘制了中频15 cycles/degree的MTF值。

总体而言，图7中的结果表明，对于相同视图密度的显示，减小元素视图的填充因子可以明显减少调节误差。此外，对于距CDP大深度位移的目标（图7(b)），适当选择填充因子还可以通过在衍射和像差效应之间取得良好平衡来改善视网膜图像的幅度和梯度。例如，在视图密度为 $0.57\,\text{mm}^{-2}$ 的显示配置中，通过将填充因子减小到0.6，对于在距CDP 1屈光度处渲染的目标，调节误差可以减小到几乎为零，并且视网膜图像的对比度幅度和梯度也明显改善。在这种情况下，采用填充因子0.6可能是有利的，它在距CDP ±1屈光度的深度范围内提供可忽略的调节误差和高图像对比度。对于视图密度为 $1.27\,\text{mm}^{-2}$ 或更高的显示配置，减小填充因子主要改善大位移目标的调节误差，但对图像对比度和对比度梯度改善很小甚至产生不利影响，因为衍射效应开始占主导，因此没有显示出明显的好处。

## 6. 结论

我们描述了一个广义框架来建模光场显示方法的成像过程，并提出了一种系统化方法来模拟和表征LF-3D显示所渲染的视网膜图像质量和调节响应。我们进一步利用该框架研究LF-3D显示设计中最优视图采样的权衡和准则。通过考虑眼部因素和显示因素，我们确定增加视图密度通常会导致DOF增加和调节误差减小，但以空间分辨率和图像对比度为代价。最大可实现空间分辨率随视图密度增加而降低，直到系统在视图密度 $1.27\,\text{mm}^{-2}$（对应跨眼瞳3×3视图）时达到衍射主导。在视图密度为 $1.27\,\text{mm}^{-2}$ 或更高时，可获得的空间分辨率几乎与深度位移无关，但相应的图像对比度与较低视图密度的显示相比可能显著受损。对于只能负担较低视图密度（如 $0.57\,\text{mm}^{-2}$ 或更低）的显示，可以适当减小元素视图的填充因子，以改善视网膜图像的幅度和梯度并减少调节误差。总体而言，本文提供了一个框架，可以通过优化关键参数来客观预测LF-3D显示的性能并指导其设计。未来，我们计划构建一个高质量、紧凑的LF-3D显示，并进行进一步实验以验证我们的方法。

## 基金资助

本研究部分由国家科学基金会（National Science Foundation）资助，资助号14-22653，以及Google Faculty Research Award资助。

## 免责声明

Hong Hua博士在Magic Leap Inc.拥有已披露的财务利益。该安排的条款已适当披露给亚利桑那大学，并由机构审查委员会根据其利益冲突政策进行审查。
:::