---
title: "A Perception-driven Hybrid Decomposition for Multi-layer Accommodative Displays"
icon: note-sticky
---

::: details Chinese Translation
---
title: 面向多层自适应显示器的感知驱动混合分解
---

# 面向多层自适应显示器的感知驱动混合分解

**Hyeonseung Yu, Mojtaba Bemana, Marek Wernikowski, Michał Chwesiuk, Okan Tarhan Tursun, Gurprit Singh, Karol Myszkowski, Radosław Mantiuk, Hans-Peter Seidel, Piotr Didyk**

IEEE Transactions on Visualization and Computer Graphics, Vol. 25, No. 5, May 2019

## 摘要

多焦平面（multi-focal plane）和多层光场（multi-layered light-field）显示器是解决真实世界中所有视觉线索（visual cues）问题的有前景的方案。遗憾的是，这些设备通常需要昂贵的优化（optimization）来计算输入光场（light field）或焦栈（focal stack）的合适分解（decomposition），以驱动各个显示层。尽管这些方法提供了接近正确的图像重建（image reconstruction），但显著的计算成本阻碍了实时应用（real-time applications）。一种简单的替代方案是线性混合（linear blending, LB）策略，它利用深度信息（depth information）分解单个2D图像。该方法提供实时性能，但在遮挡边界（occlusion boundaries）和非朗伯表面（non-Lambertian surfaces）上产生不准确的结果。本文提出了一种基于感知的混合分解（perception-based hybrid decomposition）技术，结合了上述策略的优势，同时实现实时性能和高保真结果（high-fidelity results）。其基本思想是仅在感知上更优的区域（例如中央凹处的深度不连续）应用昂贵的优化，而在其他区域回退到成本较低的线性混合。我们提出了一个完整的、感知驱动的分析（perception-informed analysis）和模型，局部确定应应用两种策略中的哪一种。该预测随后被我们的新合成方法（synthesis method）用于执行图像分解。结果在自定义多平面显示器（multi-plane display）上通过用户实验（user experiments）进行了分析和验证。

**索引词**——3D显示器（3D displays）、渲染（rendering）、调节（accommodation）、感知（perception）

## 1 引言

近年来，头戴式显示器（head-mounted displays, HMDs）已成为虚拟现实（virtual reality, VR）和增强现实（augmented reality, AR）的重要技术，目前在游戏、视频、医疗、仿真和航空等多个领域具有众多潜在应用。立体HMD可以显示具有双目视差（binocular disparity）的3D内容，双目视差是大脑立体视觉（stereopsis）和深度感知（depth perception）的关键线索之一。由于双目视差在HMD中的使用已经成功商业化，研究努力最近转向通过引入对其他类型线索的支持来增强3D感知。忠实重建虚拟3D内容的一个关键要求是再现正确的调节线索（accommodation cues），它通过触发眼睛焦距（focal distance）的变化来实现自然的深度感知[5,21]。然而，开发具有正确调节线索的HMD是一项极具挑战性的任务，因为光学（optics）对硬件设计施加了限制。这方面的任何改进都必须满足消费产品的要求，例如具有小形状因子（form factor），但通常这些要求与显示器的光学能力（如视场角（field of view, FOV）和显示分辨率（display resolution））之间存在权衡[13]。除了这些硬件挑战外，为此类显示器生成3D内容是另一个重要问题，因为与2D图像相比，它需要高效处理大量数据。此外，始终存在与不同显示架构兼容性的问题[19]。

最近的研究表明，多层显示器（multi-layer displays），如多平面显示器（multi-plane displays）或光场显示器（light-field displays），是HMD提供接近正确调节线索的实用解决方案[13,19]。多层系统中渲染的一个关键步骤是将输入场景分解为层，以实现正确的3D感知[37]。最直接的分解方法是线性混合（linear blending, LB），其中输入是带有深度图（depth map）的单个视点图像[2,29]。尽管该技术在计算上高效，但通常在遮挡边界或非朗伯表面上失败。为克服这一限制，已提出两种方法：视网膜优化（retinal optimization, RO）[35,37]和光场合成（light-field synthesis, LFS）[16,25]，分别基于焦栈和4D光场优化分解。改进的质量以高计算成本的优化为代价（Mercier等人报告的512×512分辨率下5Hz[35]）以及输入生成。此外，尽管这些技术在遮挡边界表现更好[48]，但它们在驱动眼睛调节方面可能表现更差[35]。

为了结合不同算法的期望特性，最有前景的解决方案是设计混合分解（hybrid decomposition）技术。这种方法可以根据场景内容局部选择分解方法，以获得最佳感知质量。对于实时渲染应用，这种混合分解必须高效实现。得益于GPU硬件的最新发展，新显卡引入了用于大规模计算任务的独立核心（例如最近发布的Nvidia RTX平台），这鼓励此类内容相关的局部优化与传​​统图形管线（graphics pipeline）并行执行。然而，为了提出鲁棒的混合算法，需要清晰理解各种分解方法之间的感知质量差异。到目前为止，很少有研究比较LB、LFS和RO方法的视觉质量。此外，导致LB方法在遮挡边界失败的条件在先前工作中尚未被彻底研究。

为解决这些问题，我们提供了不同分解方法的感知评估（perceptual evaluation），并提出了感知驱动的混合分解技术。在本文的第一部分，作为混合分解的预备步骤，我们引入了一种改进的注视 contingent LFS（gaze-contingent LFS）方法，该方法仅在瞳孔（pupil）内生成输入视点。我们证明该解决方案以显著更低的计算成本实现了与RO相似的结果。因此，我们专注于注视 contingent LFS，并在考虑中省略RO。在第二部分，我们提出了一种感知评估方法，以确定对于哪些多平面显示配置和场景内容，廉价的LB可以在不损失视觉质量的情况下应用，以及何时需要注视 contingent LFS。

稿件的关键贡献包括：

- 用于增强重建质量的注视相关LFS视点采样（gaze-dependent viewpoint sampling）；
- 一系列有针对性的感知实验，测量LB和LFS在各种空间频率（spatial frequencies）、亮度对比度（luminance contrasts）、深度配置（depth configurations）和离心率（eccentricities）下获得的视觉质量差异；
- 用于LB和LFS之间可见差异预测的领域特定结构相似性指数（structural similarity index, SSIM）校准，将感知洞察推广到感知实验范围之外；
- LB和LFS分解的统一优化框架（unified optimization framework）；
- 同时代数重建技术（simultaneous algebraic reconstruction technique, SART）在CUDA上的高效适配，用于实时分解。

## 2 背景与先前工作

在本节中，我们概述支持调节线索的近眼显示器（near-eye displays）、针对此类显示器的图像分解算法，以及本文核心的注视渲染（foveated rendering）的选定方面。

### 2.1 自适应近眼显示器

**多平面显示器** 多平面显示器将图像投影到不同深度平面上，形成接近正确的3D体积图像（volumetric images）。系统架构可分为两类：基于时间复用（time-multiplexing）与可切换透镜（switchable lenses）的系统[12,28]，或基于分束器（beamsplitters）和多个物理屏幕的系统[2,29]。时间复用系统可以设计为更小的形状因子，但对高刷新率屏幕和快速可调焦设备（fast tunable-focus devices）的需求是主要障碍。尽管多屏幕系统的主要缺点是大形状因子，但它们提供比时间复用系统更大的FOV。因此，我们采用此设计来测试我们的渲染策略。两种架构的另一个主要障碍是需要眼动追踪（eye tracking），因为图像是为固定观看位置生成的。最近，焦面显示器（focal surface displays）被开发用于表示连续3D图像[34]。它们在单平面生成的情况下消除了眼动追踪的需求，但计算要求高且基于昂贵的LCoS SLM。另一种避免眼动追踪的方法是在多个注视点执行逐区域优化，但它需要昂贵的优化和精确校准的眼旋转轴[24]。由于眼动追踪是实际多平面系统设置中的 essential 组件，我们进一步利用眼动追踪系统来开发注视渲染策略。

**光场显示器** 光场显示器控制显示器产生的光的4D射线空间（4D ray space），以产生运动视差（motion parallax）和辐辏线索（vergence cues）。最近，基于微透镜（microlenses）的支持聚焦线索的光场显示器被提出[14,22]。然而，这些设计在角度分辨率（angular resolution）和空间分辨率（spatial resolution）之间存在固有的权衡。基于多层架构的光场显示器[15,30,36]已被证明是提供聚焦线索的有效平台。我们的渲染策略主要建立在具有调节线索的加法光场显示器（additive light-field displays）原理之上[36]。

**其他方法** 全息显示器（holographic displays）可以投影真实世界场景的复制品并提供准确的聚焦线索[47]。然而，数字波前调制器（digital wavefront modulators）的有限像素尺寸和分辨率在眼盒尺寸（eyebox size）和FOV之间施加了显著权衡[31]。另一种方法是用可调焦设备动态改变2D图像平面的深度[3,8]。尽管观看者可以以正确的调节线索观察图像，但动态系统的需求可能导致延迟问题。除了生成完整的聚焦线索外，辐辏-调节冲突（vergence-accommodation conflict）也可以通过投影全聚焦图像（all-in-focus images）来缓解[17]。然而，这种方法在空间分辨率和可再现聚焦范围之间存在权衡。最近还表明，适当渲染色差（chromatic aberration）可以在不改变光学聚焦线索的情况下有效触发调节[6]。

### 2.2 多层显示器的分解算法

**光场显示器** 在多层光场显示器中，光场由多层上的一组像素参数化。对于乘法显示器（multiplicative displays），优化系统以张量形式描述并通过各种分解算法求解[16,45]。基于偏振LCD[23]或全息光学元件反射像素强度非相干求和[24]的加法光场显示器也已被提出。对于这些架构，LFS被表述为线性最小二乘误差问题（linear least-squares error problem），并通过同时代数重建技术（SART）进行在线计算[4]或信赖域方法（trust-region method）进行离线计算[7]。在LFS中，目标光场的生成需要高计算成本，实时性能仅通过减少迭代次数实现[16,23]。为提高渲染速度，提出了一种自适应采样策略（adaptive sampling strategy）[11]，但性能改进仅在离线渲染场景中得到证明。我们的方法在生成目标光场和分解过程中都节省了计算成本，通过选择性渲染和优化。此外，适配CUDA的SART修改公式使我们能够实现具有良好质量的实时渲染。

**多平面显示器** 在多平面显示器中，线性混合规则将像素值分配为与目标点和显示平面之间距离成比例[2]。尽管它可以有效触发调节[29]，但由于仅考虑单个图像和深度图，遮挡边界和非朗伯表面在LB中渲染不完美。为了正确生成无伪影场景，提出了优化焦栈的视网膜优化（RO）[35,37]。然而，目标焦栈实际上隐含包含4D光场信息[27]。因此，优化4D光场的LFS也可以用于多平面显示器架构。我们在补充信息A中提供了RO在LFS背景下的简短数学推导。我们的方法基于LFS，因为当前LFS算法的实现被证明比RO更高效。我们还在注视 contingent 渲染的背景下重新审视LFS，以提高感知图像质量并降低计算成本。

### 2.3 注视渲染

注视渲染利用注视信息通过降低周边区域的质量来提高渲染效率。这通常通过随着离心率增加降低渲染图像样本的密度来实现[10,38,41]。在自适应光场显示器中，Sun等人[40]提出了一种注视渲染解决方案，该方案考虑深度信息和当前调节状态，在OptiX渲染器中选择最佳射线方向。在我们的工作中，射线选择由多平面显示器的局部分解技术选择决定，并得到局部亮度对比度和LB引起的伪影可见性分析的支持。

## 3 概述

我们开发了感知评估方法和注视 contingent LFS（第4节）与LB的混合分解。我们的分析流程如图1所示。我们基于纹理（第5节）和深度不连续（第6节）分析3D场景，这些对质量感知和驱动调节很重要。理想情况下，我们旨在通过感知实验测试所有可能的场景。然而，由于纹理和深度不连续性的参数空间巨大，我们在有限的参数空间中对LFS和LB之间的可区分性进行感知实验。为了探索完整空间，我们校准视觉质量指标SSIM[42]来预测实验结果，并预测一般情况下的可区分性。我们使用SSIM的动机来自最近的一项研究，该研究表明SSIM和HDR-VDP[32]等高级指标在适当训练和校准相关感知数据后，在狭窄、明确定义的任务上提供相似且良好的预测[1]。具体而言，感知实验在第5.1节中对平面纹理表面进行，在第6.1节中对小离心率下的深度不连续进行。通过第5.2节和第6.3节中的SSIM校准，我们预测一般情况下的可区分性，例如第5.4节中的倾斜纹理表面或第7.1节中大离心率下的深度不连续。为了在LFS和LB可区分时选择合适的算法，我们执行SSIM分析以找到更接近 ground truth 的算法，见第5.3节和第6.2节。最后，我们选择最佳分解算法，对于纹理表面为LB，对于深度不连续为LFS，取决于深度差、亮度对比度和离心率。由于在深度不连续处需要LFS和LB之间的过渡，我们在第7.1节中开发选择规则，并在第7.2节中提出混合优化框架。

## 4 注视 contingent 光场合成的

对于我们的混合分解策略，我们评估了现有多层显示器分解方法的计算复杂度和视觉质量标准。LB是一种快速分解方法，适用于不需要精确重建的区域。另一方面，当需要高质量重建时，混合分解算法应选择更复杂的方法，如LFS和RO。虽然LFS重建稀疏的光场视图集，但RO再现从瞳孔内密集光场渲染的焦栈。尽管LFS在计算上比RO更高效，但最近的研究表明LFS存在对比度退化（contrast degradation），RO可能是保持对比度的更好替代方案[24]。然而，我们的见解是LFS中的对比度损失主要源于使用比瞳孔尺寸更大的宽眼盒，其中一些视点落在观察者瞳孔之外[16,24]。相反，RO通过仅在瞳孔内渲染密集光场并进一步处理以在多个深度生成焦点图像来提供更高水平的对比度。

当混合分解算法需要时，LFS和RO都可以用于产生高质量输出。但必须解决对比度退化问题才能获得LFS的优势。为此，我们提出了一种注视 contingent 视点采样方法，以提高LFS图像质量，相比使用宽眼盒的实现。我们的方法是仅使用来自眼动追踪器的瞳孔位置在瞳孔内生成光场视点。该解决方案有效避免了LFS方法中的对比度退化。注视 contingent 方法需要向硬件添加眼动追踪设备，但正如我们在第2节所讨论的，这一要求适用于任何实用的多焦显示器分解方法。

我们使用各种分解重建图像的模拟对比度曲线（图2）来验证所提出的注视 contingent LFS方法的质量。对比度曲线显示了不同空间频率下亮度对比度相对于调节深度的幅度。在自适应显示器中，图像对比度应在物体平面处最大化，因为对比度曲线的更高梯度更有效地驱动调节朝向物体平面[39]。为了获得对比度曲线，我们首先在1.4D和2D之间的各种焦深处生成视网膜图像（retinal images）。我们选择0.6D的间隔，因为它广泛用于在中间平面获得足够分辨率以触发调节并最小化显示平面数量[29]。然后我们使用傅里叶变换提取目标空间频率处的亮度值。最后，我们用 ground truth 对比度曲线的峰值归一化所有值。Lee[24]进行了类似的分析。我们分析了 ground truth、注视 contingent LFS、宽眼盒LFS、LB和RO。在我们的评估中，我们将注视 contingent LFS的视点数量设置为4mm直径瞳孔内的13个。我们凭经验发现，使用更多视图不会改善注视 contingent LFS的图像质量。宽眼盒情况假设8×8mm眼盒内的5×5视点。各种空间频率的正弦图案投影到放置在1.4D和2D的两个显示层之间的中间平面。分辨率设置为15cpd，这是我们显示器支持的最大分辨率。分析表明，宽眼盒LFS在约6cpd以上显著降低质量。相比之下，注视 contingent LFS在3–9cpd范围内提供与RO或LB相当的质量，这是驱动调节的关键范围[29,33]。在高空间频率下观察到明显偏差；然而，由于显示器的有限频率支持，所有算法已经无法再现正确的对比度曲线。最大可再现频率随着显示器间距减小而增加[37]。因此，我们可以得出结论，注视 contingent LFS达到RO提供的质量，适合与LB在混合分解方法中使用。从现在起，我们将注视 contingent LFS简称为LFS。

## 5 纹理对分解的影响

LB方法在受遮挡影响的区域表现不佳[37]。然而，它在其他区域相对较好地保持对比度（见图2）。因此，除遮挡边界周围那些LFS比LB给出更好结果的问题区域外，在纹理区域使用LB仍然是一个好选择。先前的工作表明，当内容具有高空间频率时，两种方法之间的差异是明显的[37]。受此观察启发，我们旨在找到应从一种分解方法切换到另一种以获得最佳质量的空间频率阈值。我们的分析包括展示具有各种斜率的平面和倾斜表面。我们首先进行感知实验，以研究观察者在我们的原型显示器上观看平面表面时两种算法不可区分的条件。然后，我们使用客观质量指标进行分析，以将我们的发现推广到倾斜表面。除了允许评估不同场景配置外，使用客观指标有助于避免由于缺乏 ground truth 而引起的任何问题。不幸的是，没有专门为此类评估设计的领域特定指标。因此，我们采用现有的全参考质量指标（full-reference quality metric），并使用从感知实验获得的数据进行校准。为此，我们使用结构相似性（SSIM）指标，它广泛用于其他领域的视觉质量客观评估[42]。

### 5.1 感知实验

我们在单眼观看设置下在两平面原型显示器上进行了感知实验。刺激由两对平面正弦图案组成。一对包含仅使用LFS生成的两个相同图案，另一对包含使用LFS和LB生成的两个不同图案。在实验中，我们使用两替代强制选择（two alternative forced choice, 2AFC）程序，要求参与者选择看起来彼此不同的那对图案。当两对显示在顶部和底部位置时，图案顺序在试验中完全随机化。我们根据不同Michelson对比度、刺激深度和6至15cpd空间频率的组合，从正确响应数计算检测概率。图3(a)显示了实验中使用的代表性刺激，其中LB刺激在图案周围有红色边框。对于该刺激，正确响应是顶部那对。共有五名参与者参加了实验。所有参与者都是天真的、付费的，并具有正常或矫正至正常的视力。显示器分辨率为15cpd，显示器间距设置为0.6D。有关实验设置的更多细节，请参见第8.2节。

我们将对应于75%检测概率的频率作为检测阈值，通过拟合心理测量S形函数（psychometric sigmoidal function）到收集的数据来计算。实验的检测概率和拟合的S形曲线如图3(b-c)所示。图3(b)是在各种刺激深度下获得的，而Michelson对比度固定为1。深度测量为距前显示器的距离，其中0.3D对应于中间平面。频率阈值在中间平面刺激时具有最小值，此时分解算法的重建质量最低[29,37]。图3(c)显示了各种对比度的结果，而刺激深度固定为0.3D。这些结果表明频率阈值随着对比度降低而增加。

### 5.2 校准SSIM

上述实验仅考虑了复杂场景中可能出现的不同纹理和深度配置的一小部分。研究更广泛刺激范围的一种选择是进行更广泛的感知实验。相反，在这项工作中，我们建议依赖图像质量指标，这些指标最近被证明在针对问题特定数据集校准时能成功模拟不同伪影的可见性[1,46]。因此，我们采用SSIM指标来预测LFS和LB方法之间的可区分性，并将其用于进一步研究。这种策略的另一个关键好处是它还允许我们将分解技术与 ground truth 图像进行比较。由于缺乏参考光场显示器，使用感知实验这具有挑战性。

我们基于SSIM的指标以两个感知图像（针对特定焦点模拟）作为输入，并计算SSIM图。该指标随后取图中的最小值作为两个图像之间的差异度量。我们首先使用此过程模拟先前的实验。为此，我们计算了LFS和LB方法在不同亮度对比度、频率和深度组合下的差异指数，假设观察者聚焦于目标物体平面。图4(a)和(b)显示了刺激的Michelson对比度固定为1和0.5时的结果。图中较小的值表示两种方法结果之间的较大差异。与图3(b)的结果类似，在中间平面（0.3D）约12cpd处观察到过渡行为，并且过渡点对于更接近显示平面的刺激向更高频率移动。图4(b)显示SSIM值在较低亮度对比度下整体增加，这与图3(c)一致。

为了将指标用作可见性预测器，我们寻求一个SSIM阈值，使其对应于可见性阈值。换句话说，所有SSIM指数高于SSIM阈值的图像区域应仅包含不可见差异，而SSIM值较小的区域包含可见差异。我们确定最佳SSIM阈值为最小化预测频率阈值与第5.1节实验中获得的测量频率阈值之间RMS误差的值。最低误差在SSIM阈值为0.9时获得。我们其余评估基于此值。

### 5.3 与 ground truth 的比较

我们应用SSIM分析来选择更接近模拟 ground truth 的算法。我们首先以与图4(a)相同的方式获得两个SSIM图，分别将LFS与 ground truth 比较，LB与 ground truth 比较。然后我们取LFS的SSIM图与LB的SSIM图之间的逐像素差异。结果如图4(d)所示。我们观察到LB在虚线半圆内的区域更好地再现 ground truth，根据我们之前的分析，LFS和LB在该区域是可区分的。在该区域外，LFS表现更好，特别是在低频下，但由于不可区分性，使用LB仍然可接受。

有趣的是，这些结果表明计算高效的LB在高空间频率下提供比计算昂贵的LFS更高保真度的重建。尽管先前的研究[37]和我们的分析（图2）表明这种高对比度重建可能导致不正确的对比度曲线，但眼睛调节主要由4-8cpd驱动，LB在高频下再现对比度梯度的失败可以忽略不计[29]。此外，应该注意的是，即使LFS或RO在这些情况下也无法再现正确的对比度曲线，如图2所示。因此，我们选择LB作为在视网膜图像中提供高对比度的最佳算法。

### 5.4 推广到倾斜表面

在许多研究中，重建质量已在固定深度的平面上进行了测试[24,29,37]。然而，大多数3D场景包含各种倾斜表面。在这里，我们将分析扩展到具有各种斜率的倾斜表面。在每个空间频率下，我们生成高达最大斜率0.1D/像素的倾斜表面。在我们0.6D间距的显示原型中，该最大斜率对应于从前显示器延伸到后显示器的6像素宽倾斜表面。由于较少数量的像素无法完全表示最小空间频率的一个周期，我们将更陡的表面视为遮挡边界。在之前的平面表面分析中，我们比较了目标刺激平面处的焦点图像。然而，在存在倾斜表面时，应在每个可能的焦点状态检查重建质量。因此，我们首先计算两层之间步长为0.1D的7个焦点图像。对于每个算法的每个焦点图像，我们在与 ground truth 焦点图像的比较中找到最小SSIM值。在所有焦深中，我们再次选择最小SSIM以找到最坏情况。然后我们取LFS和LB的SSIM图之间的差异来计算与 ground truth 的接近程度，如图4(e)所示。可区分区域的边界用灰色虚线表示。与平面表面类似，两种方法在高空间频率纹理低斜率下是可区分的。在该可区分区域内，LB仍然比LFS表现更好。

总之，我们的分析表明，对于具有正弦图案作为纹理的平面和倾斜表面，LB和LFS方法仅在高空间频率纹理下可区分，并且当它们可区分时，LB提供更高保真度的重建。由于这适用于中央凹视觉，很明显同样的算法也适用于周边视觉，因为周边区域的对比敏感度下降。

## 6 深度不连续对分解的影响

影响分解质量的另一个因素是带有遮挡边界的两个表面之间的深度差。在这里，我们研究了LFS和LB之间的可区分性作为深度差、亮度对比度和离心率的函数。与第5节中空间频率的分析相反，我们发现LFS总是比LB更接近 ground truth，但我们的目标是明确识别LB仍可在不引起任何可见质量损失的情况下使用的条件。

### 6.1 感知实验

与第5.1节中的感知实验类似，我们遵循2AFC程序，要求参与者选择由不同图案组成的对。对于每个亮度对比度和离心率，我们采用Quest程序来找到LB变得可区分的深度差阈值[44]。深度差范围从0.05D到0.6D，步长为0.05D。图5(a)展示了两个代表性刺激。前景物体固定在前显示器上，我们改变被遮挡物体的深度。对于较高离心率下的实验，注视方向由目标绿色十字引导，观察者的注视位置使用眼动追踪器监测。为了避免因意外扫视导致的错误测量，当注视位置稍微偏离目标十字时，刺激被隐藏。整个刺激集跨越3°视角。为了避免显示器边界附近像差导致的图像退化，我们将刺激位置固定在显示器中心，并改变目标十字的位置以控制刺激离心率。该实验的结果如图5(b–d)所示。如预期，我们观察到深度差阈值随离心率增加而增加。这意味着人类视觉系统（human visual system, HVS）对周边视野中LB产生的不正确边缘不太敏感，这为我们提供了在周边边缘使用LB而非LFS以提高性能的灵活性。另一个观察是，LB和LFS分解之间的差异在低亮度对比度边缘处高度可区分，这一发现与纹理分析的方向相反，在纹理分析中，LB和LFS之间的差异随亮度对比度降低而减小，如图4(a,b)所示。请注意，在遮挡边界处，感知到来自聚焦和散焦图像区域的混合信号，这在局部纹理感知中不是这种情况。在下一节中，我们进一步分析这一有趣趋势。

### 6.2 边缘轮廓分析

为了阐明遮挡感知，我们研究了在观察前平面和后平面之间的深度边缘时，由LB和LFS在中央凹处产生的1D亮度轮廓（图6）。我们假设眼睛始终聚焦在前平面，这导致最强的伪影[37]。

图6中的E-1—E-3类型显示了前平面和后平面亮度值相同的深度不连续。在这种情况下，LB分解中的伪影图案可归因于两个因素的相互作用：后平面的光学模糊（optical blur）和我们两平面显示器中的亮度可加性（第2.2节）。随着模糊信号的能量随后平面亮度增加，伪影的绝对幅度在E-3情况下大于E-1情况。然而，类似于Weber定律，伪影可检测性取决于其相对于均匀背景的亮度对比度；因此，E-1—E-3类型具有相似的阈值（图5(b)）。一般来说，眼睛对这种类型伪影的敏感度相对较高，因为均匀背景下的对比度检测阈值相对较低[26]。伪影对比度随深度不连续增加，因此即使对于小深度差也容易检测到（图5(b)）。

图6中的F-1—F-3类型显示了前平面亮度值高于后平面对应值的深度不连续。与E-1—E-3类型类似，产生相似的伪影图案，但这次它们叠加在作为对比掩蔽（contrast maskers）的对比边缘上[26]。有效地，此类伪影的对比度辨别阈值升高，这需要显著增加深度不连续才能使伪影可见（图5(b)）。

图6中的B-1—B-3类型显示了后平面亮度值高于前平面对应值的深度不连续。这次伪影图案嵌入边缘亮度轮廓中，可能导致更模糊的边缘外观。尽管如此，HVS对此类伪影图案的敏感度与F-1—F-3类型相似（图5(b)），对于相同的亮度对比度，深度阈值非常接近（F-1和B-1，F-3和B-3类型）。这一观察不适用于F-2和B-2类型，这可能归因于LFS由于约束优化中产生的强度饱和而导致的不完美亮度轮廓。有趣的是，B-1—B-3类型的参与者响应方差高于其F-1—F-3对应类型。

虽然我们没有对离心率情况（图5(c-d)）进行详细分析，但总体上可以做出类似的观察。

### 6.3 校准SSIM

与第5.2节中之前的分析类似，我们校准SSIM以预测感知实验的结果（第6.1节）。我们不使用之前的检测阈值，而是独立推导用于检测遮挡处伪影的最佳SSIM。这一策略遵循[1,41]中的观察，其中针对每种伪影类型的特定训练导致SSIM指标预测的改进。

对于亮度对比度和深度差的每种组合，我们生成LFS和LB的前焦点图像，并计算两种算法之间SSIM图中的最小值。为了模拟周边视觉中的感知图像，我们根据Watson[43]的定量HVS模型应用具有截止频率的高斯模糊。预测深度差与实际深度差之间的RMS误差最小，约为0.70–0.83（图7(a)），我们保守地选择最大值作为检测阈值。SSIM预测的深度差阈值如图7(b–d)所示，针对各种离心率。与图5(b–d)中用户实验的方差相比，误差通常可接受。然而，SSIM预测产生的深度阈值对于F型失真始终太大，对于B型太小（图6）。这种SSIM敏感度的差异可能归因于第6.2节中讨论的失真轮廓差异。在进一步的考虑中，我们依赖对B型更保守的预测。

使用校准的SSIM，我们可以预测更大视场和扩展屈光度范围（dioptric range）的显示配置中更大离心率的深度阈值。基于这些预测，结合中央凹和近离心率（第6.1节）的实验结果，我们在下一节中研究用于找到应用LFS区域的选择规则。

## 7 统一优化

我们的分析表明，LB可以应用于所有纹理表面（第5节）。对于遮挡边界，我们需要根据亮度对比度、深度差和离心率选择性应用LFS（第6节）。在本节中，我们基于遮挡分析建立LFS的选择规则，并提出统一优化以整合LB和LFS。

### 7.1 选择规则

我们设计LFS的选择规则作为Michelson对比度、离心率和深度的函数。我们首先将背景和前景亮度的每种组合表示为Michelson对比度。在这种情况下，F-1和B-1、F-2和B-2、F-3和B-3以及E-1–E-3类型具有相同的对比度。对于给定对比度的两个或三个不同深度阈值，我们选择最小的深度阈值以站在保守一侧。在我们的SSIM预测中，我们还旨在研究大离心率下伪影的感知，预期会导致更大的深度阈值。为了检查超过0.6D的深度间隔，我们模拟连续层之间具有0.6D间隔的四平面显示器。我们的实验结果仍然适用于该显示配置，因为LB仅将值分配给两个相邻平面；因此，对于间隔小于0.6D的边缘，LB在我们的显示器和四平面显示器中的行为相同。在图8中，我们将深度阈值外推到50°离心率。然后，我们将3D表面拟合到预测的深度阈值。从感知实验获得的深度阈值用红点标记，来自SSIM的预测阈值用蓝点表示。尽管需要进一步的感知实验确认，但我们的预测表明，在未来宽视场多层显示器中可能获得巨大的计算增益。在我们的实现中，我们将LFS应用于深度差大于预测表面上深度阈值的情况。

基于选择规则，我们生成指示需要LFS区域的掩码（mask）。图12中鱼场景的掩码生成示例如图9所示。从深度图（图9(a)）和Michelson对比度图（图9(b)），我们生成用于中心注视方向的LFS应用掩码（图9(c)）。A和B情况显示了由于高离心率下敏感度降低而从掩码中消除的遮挡边界。C情况是图6中E型边缘的示例。尽管该边缘具有小的深度差，但由于其与附近边缘相比更低的亮度对比度，它仍然被掩蔽。

### 7.2 统一分解框架

我们提出了一种统一优化方案，以LB作为约束求解LFS。在实践中，我们可以分别计算LFS和LB，并在交叉区域混合结果。然而，记住LFS需要约束最小二乘优化，使用LB作为LFS的边界条件可以在交叉处提供平滑过渡。LFS的原始分解算法可以写成以下形式：

$$
\begin{bmatrix}
L(v,u_1) \\
L(v,u_2) \\
\vdots \\
L(v,u_K)
\end{bmatrix}_{(KN)\times 1}
=
\begin{bmatrix}
P_{11} & P_{12} & \cdots & P_{1D} \\
\vdots & \vdots & \ddots & \vdots \\
P_{K1} & P_{K2} & \cdots & P_{KD}
\end{bmatrix}_{(KN)\times(DN)}
\begin{bmatrix}
x_1 \\
x_2 \\
\vdots \\
x_D
\end{bmatrix}_{(DN)\times 1}
\tag{1}
$$

这里我们采用光场的两平面参数化。$v$ 表示光场平面上的空间坐标，$u$ 表示瞳孔上的空间位置。$L(v,u_k)$ 是给定视点 $k$ 的向量化2D图像，$x_d$ 是显示层 $d$ 上的向量化2D像素值。$K$ 是视点数量，$D$ 是层数。不失一般性，我们假设每层和目标光场中的像素数均等于 $N$。在实践中，目标光场可以具有不同的分辨率。投影矩阵 $P$ 的子矩阵 $P_{kd}$ 定义如下[25]：如果 $L(i,u_k)$ 与 $(x_d)_j$ 相交，则 $(P_{kd})_{i,j}=1$，否则为0。

我们将每个分量分为两个区域：掩蔽区域和未掩蔽区域。我们对掩蔽区域应用完整分解，对未掩蔽区域应用线性混合规则。下标 $M$ 表示"掩蔽"，$U$ 表示"未掩蔽"。

$$
L(v,u_k) = \begin{bmatrix} L(v,u_k)_M \\ L(v,u_k)_U \end{bmatrix}, \quad
P_{kd} = \begin{bmatrix} P_{kd,M} \\ P_{kd,U} \end{bmatrix}, \quad
x_d = \begin{bmatrix} x_{d,M} \\ x_{d,U} \end{bmatrix}
\tag{2}
$$

然后原始方程可以重写如下：

$$
\begin{bmatrix}
L(v,u_1)_M \\
L(v,u_1)_U \\
L(v,u_2)_M \\
L(v,u_2)_U \\
\vdots \\
L(v,u_K)_M \\
L(v,u_K)_U
\end{bmatrix}_{(KN)\times 1}
=
\begin{bmatrix}
P_{11,M} & P_{12,M} & \cdots & P_{1D,M} \\
P_{11,U} & P_{12,U} & \cdots & P_{1D,U} \\
P_{21,M} & P_{22,M} & \cdots & P_{2D,M} \\
P_{21,U} & P_{22,U} & \cdots & P_{2D,U} \\
\vdots & \vdots & \ddots & \vdots \\
P_{K1,M} & P_{K2,M} & \cdots & P_{KD,M} \\
P_{K1,U} & P_{K2,U} & \cdots & P_{KD,U}
\end{bmatrix}_{(KN)\times(DN)}
\begin{bmatrix}
x_{1,M} \\
x_{1,U} \\
x_{2,M} \\
x_{2,U} \\
\vdots \\
x_{D,M} \\
x_{D,U}
\end{bmatrix}_{(DN)\times 1}
\tag{3}
$$

由于线性混合规则应用于单个图像，我们对于 $k>1$ 消除 $L(v,u_k)_U$、$P_{kd,U}$ 和 $x_{d,U}$，假设 $u_1$ 是中心视点。然后，未掩蔽区域仅用中心视点 $L(v,u_1)_U$ 处理。

$$
\begin{bmatrix}
L(v,u_1)_M \\
L(v,u_1)_U \\
L(v,u_2)_M \\
\vdots \\
L(v,u_K)_M
\end{bmatrix}_{(N+(K-1)N_M)\times 1}
=
\begin{bmatrix}
P_{11,M} & P_{12,M} & \cdots & P_{1D,M} \\
P_{11,U} & P_{12,U} & \cdots & P_{1D,U} \\
P_{21,M} & P_{22,M} & \cdots & P_{2D,M} \\
\vdots & \vdots & \ddots & \vdots \\
P_{K1,M} & P_{K2,M} & \cdots & P_{KD,M}
\end{bmatrix}_{(N+(K-1)N_M)\times(DN)}
\begin{bmatrix}
x_{1,M} \\
x_{1,U} \\
x_{2,M} \\
x_{2,U} \\
\vdots \\
x_{D,M} \\
x_{D,U}
\end{bmatrix}_{(DN)\times 1}
\tag{4}
$$

通过应用线性混合，我们可以将投影矩阵的维度从 $(KN)\times(DN)$ 降低到 $(N+(K-1)N_M)\times(DN)$，其中 $N_M$ 表示掩蔽区域中的像素数。例如，如果 $K=9$，$D=3$，$N_M=N/4$，则维度从 $(9N)\times(3N)$ 变为 $(3N)\times(3N)$。

然而，求解缩减的分解问题并不能提供正确答案，因为 $x_{d,U}$ 没有足够的约束。多视点图像对每个像素值施加约束，但单视点不能。因此，像素值应根据线性混合规则单独计算，并在每个迭代步骤中替换。

## 8 实现

### 8.1 渲染与分解

我们的渲染管线分为四个步骤：(1) 渲染中心视点图像和深度图，(2) 计算LFS的掩码，(3) 在掩蔽区域渲染额外视点图像，(4) 使用SART执行LB和迭代分解。在没有任何掩码的完整光场合成情况下，我们以1200×1200分辨率、1射线/像素渲染9个视图。对于我们的优化分解，我们首先渲染单个2D图像和深度图。通过分析亮度对比度和深度梯度图，我们根据第7.1节的标准计算掩蔽区域。接下来，仅在掩蔽区域生成瞳孔内除中心图像外的8个视点图像。与生成完整光场相比，我们的选择性渲染可以大大减少计算时间。从渲染的目标场景中，我们使用统一分解框架（第7.2节）计算最优分解图像。在此阶段，我们还通过在CUDA中开发SART的高效适配，减少了传统SART实现的优化时间。更多细节可在补充信息C中找到。渲染系统使用Nvidia OptiX光线追踪器实现，这使得给定掩码的选择性渲染具有最小开销。渲染器由配备3.60GHz Xeon CPU和32.0GB RAM、单块Nvidia GTX 1080TI显卡的PC驱动。

### 8.2 眼动追踪多层自适应显示器

我们构建了一个两平面VR显示器来测试渲染策略。设置示意图和照片如图10所示。对于每只眼睛，来自两个2560×1440 LCD显示器（Topfoison TF60010A）的图像通过分束器（Edmund Optics #64-408）组合，并用消色差透镜（Thorlabs AC508-080-A）放大。眼动追踪器（Pupil Labs）放置在两个透镜正后方。右眼的光学系统安装在用于调节瞳距的线性平移台上。到前虚拟平面和后虚拟平面的屈光度距离分别设置为2.0D和1.4D。显示器分辨率为1200×1200，显著高于迄今为止报道的光场显示器[16,24,35]。FOV为40°，系统的角分辨率为15cpd。我们的系统具有足够高的分辨率和足够大的FoV来研究注视效果，而当前VR和AR系统的分辨率很少超过10cpd，这对于注视渲染来说相当有限。

## 9 结果

我们渲染三个不同的场景来测试我们的渲染策略。我们首先评估优化算法的计算时间。然后，我们在显示原型上和使用模拟比较我们的方法与LB和LFS的视觉质量。

### 9.1 性能

我们在单眼观看期间测量整个管线的总渲染时间。对于图12中的三个场景，我们的混合方法和完整LFS的渲染和分解时间在表1中测量。所有分解执行10次迭代。随着着色器/几何复杂度变高，渲染时间增加。然而，我们的混合方法相对于完整LFS的计算节省更加明显，因为在许多场景区域我们仅需要单个视图用于LB，可以避免完整LFS渲染。我们还观察到分解时间仅取决于掩蔽区域的百分比。我们的测试场景平均包含5.19%的LFS区域。测得的帧率为鱼场景84Hz（×4.25）、骰子场景60Hz（×4.06）、森林场景103Hz（×4.50）。括号中的值表示减去单视图渲染固定成本后相对于完整LFS的加速比。如果场景包含许多深度边缘，我们混合方法的性能增益会降低，因为大多数区域应使用LFS渲染。对于双目观看条件，立体场景顺序渲染。在这种情况下，总渲染时间增加2倍。

为了测试掩蔽区域百分比的影响，我们还测量了鱼场景各种掩蔽区域的时序，如图11所示。在这里，我们随机生成掩码，而不是使用第7.1节选择规则生成的掩码。零百分比对应于仅LB渲染。总优化时间随着掩蔽区域增长而线性增加。这一趋势意味着对于随机掩蔽区域，选择性渲染的开销最小。

### 9.2 比较

对于每个场景，我们从显示原型捕获照片并模拟感知图像，如图12所示。我们比较三种算法：LB、完整LFS和我们的优化。假设注视方向朝向中心来计算掩码。对于模拟图像，我们计算相对于 ground truth 的SSIM，ground truth 是用密集光场生成的焦点图像。SSIM图表明LB主要在遮挡边界处产生强烈伪影。此外，我们算法中LFS和LB之间的边界不产生任何明显的不连续性，证实了统一分解框架的有效性。然而，在LFS和我们的方法的捕获图像中，边缘周围可见光晕效应（halo effects）。我们发现两个显示层之间颜色校准的小误差导致了此类伪影，这些伪影在模拟中不可见。

鱼和骰子场景展示了图6中分析的各种边缘重建方面。蓝色鱼和灰色骰子是E-3和E-2型遮挡的示例。LB产生锐利对比度，而LFS产生平滑过渡。另一方面，如黄色鱼和红褐色骰子周围所见，来自LB的B-2型边缘看起来模糊，但在我们的方法中获得锐利边缘。沿鱼白色部分或橙色骰子的边缘呈现F-2型轮廓。由于前景物体更亮，三种算法之间的差异不太明显。

森林场景展示了纹理区域的重建质量。倾斜草场的高频特征在LB和我们的方法中得到保留，但在LFS中被模糊掉，这从图4(e)中可以预期。尽管我们的方法提供更好的图像质量，但这种增强的对比度可能导致不正确的对比度曲线，如图2所示。然而，远焦图像仍然看起来比草场上的聚焦图像更模糊，这表明LB在高空间频率下的失败不影响驱动调节的有效性[29]。另一方面，黄色和绿色树木上的低频纹理以LFS稍高的对比度重建，这从图4(d)的低频区域可以预期。然而，对于这些区域，两种方法之间的差异很微妙，因此根据我们的感知实验和SSIM预测，它们是不可区分的。

### 9.3 时间一致性

我们在动态场景上测试我们的方法的时间一致性（temporal coherence），这是实时方法的关键用例。由于我们的感知发现允许我们对纹理区域一致地使用LB，时间变化仅发生在边缘周围。由于边缘上的阈值函数基于LB和LFS之间的不可区分性推导（第7.1节），当LFS和LB之间的切换发生在阈值附近时，可以实现平滑过渡。我们首先在两个动态场景中测试过渡行为。物体和相机运动期间的结果分别在补充视频中的场景1和场景2中给出。在两种情况下，我们假设注视方向朝向中心，用红框标记。捕获和模拟的视频在注视位置附近的边缘周围没有显示任何明显的伪影。在周边区域，两种算法之间的过渡有时可见，但在实际观看条件下，由于HVS敏感度降低，这些边界不明显。在场景1中，我们观察到高空间频率纹理周围的渲染伪影，这些伪影源于所使用的低采样率（1射线/像素），与我们的掩码质量无关。为了解决这个问题，未来可以采用时空光线追踪方法（space-time ray-tracing methods）以获得更好的渲染质量[9]。为了更好地可视化各种伪影，我们还计算了使用我们方法生成的图像与 ground truth 之间的SSIM图。这里，ground truth 计算为用密集光场生成的焦点图像。SSIM图表明，由于使用单射线/像素和高空间频率的不完美重建，高空间频率纹理没有明显偏差，如第2节所讨论。SSIM视频还显示周边遮挡边界处的误差，但由于注视效果，它不明显。尽管这些伪影在SSIM图中清晰可见，但当单独观察渲染视频而不与 ground truth 比较时，它们不会表现出显著的伪影。

我们还在补充视频中的场景3中测试了使用实际眼动追踪器时的掩码稳定性，以了解我们的方法在存在注视位置测量噪声时的表现。由于物理限制，不可能在观察者使用显示器时捕获场景。因此，我们使用从观察者实际观看会话记录的注视位置捕获结果。为了提高我们方法的稳定性，我们对注视输入应用了Kumar[20]提出的去噪方法的简化版本。在我们的视觉检查中没有检测到可见伪影，这表明我们的混合方法在使用眼动追踪器时能够表现良好。

## 10 评估

为了验证我们方法的感知质量，我们进行了一项用户实验，在双目设置中比较（LB，我们的方法）和（注视 contingent LFS，我们的方法）对于四个静态场景。为了模拟第4节中的注视 contingent 采样，我们显示注视方向刺激并投影针对给定注视方向优化的分解图像。为了允许调节变化，注视方向刺激设置为双眼2°视角的矩形框。这个小注视变化不会在注视 contingent LFS 中引入新分解图像的生成。指示受试者将注视方向保持在框内，但判断整体图像质量。在每次试验中，用户被要求选择产生更好图像质量的场景。在每个场景中，用户比较五个不同注视方向的场景质量。六名受试者参与了实验。感知评估的结果如图13所示。我们观察到我们的方法相对于LB的高偏好，并且两种方法之间的差异在二项检验中具有统计学显著性（所有场景 p<0.05）。这可以归因于我们的方法中更好的边缘重建。在森林场景中，LB和我们的算法之间的差异减小，因为该场景主要由没有遮挡的纹理区域组成。在与LFS的比较中，我们的算法在鱼和骰子场景中显示出相似的偏好（p>0.50），这表明观察者对两种方法无差异。考虑到这两个场景包含许多遮挡边界，用户研究的结果表明我们第7.1节中的掩码算法成功工作。然而，受试者在包含高频特征的森林场景中更喜欢LFS而非我们的方法，差异显著（p<0.05）。尽管我们没有正式调查，但受试者报告说他们更喜欢LFS中的模糊纹理而非我们的（图12）。由于高频纹理的重建需要精确对齐，小瞳孔和头部运动可能导致这些特征被感知为噪声图案。

## 11 局限性

**显示** 我们的光学系统基于放大透镜；因此，系统在外部区域受到像差的影响。具有全息光学元件的多平面显示器[24]可能是减少图像退化的良好候选。尽管我们的设计提供了相对宽的40° FOV，但仍小于当前VR显示器。两平面显示器中的屈光度范围也有限。因此，需要在具有更大屈光度范围的宽FoV多平面显示器中进一步验证我们的遮挡分析。开发具有扩展屈光度范围的显示器还可以在散焦状态的背景下研究遮挡边界上的注视规则，而我们的研究中仅考虑了离心率。与高离心率下的模糊伪影类似，眼睛焦点与边缘之间的大深度差也可以降低对边缘伪影的敏感度。我们的原型目前缺乏测量调节状态的设备[18,35]。评估不同优化驱动调节的有效性将是重要的未来工作。

**感知** 在这项工作中，我们依赖特定的图像质量指标（SSIM）。由于图像质量评估仍然是一个开放问题，我们的详细掩码聚合可能受到SSIM不准确性的影响。正如在验证实验中观察到的，SSIM的预测没有考虑由观看条件（如瞳孔运动和错位）引起的伪影。由于感知图像在很大程度上取决于焦点状态，需要一种能够有意义地比较光场的质量指标。这种指标应在考虑显示器在再现光场方面的特定限制后应用。此外，能够预测由此类再现光场诱导眼睛调节能力的指标将是可取的，以推导我们方法中可能的新注视规则。我们将所有这些有趣且困难的问题留待未来工作。

**渲染** 在这项工作中，我们专注于朗伯场景，处理光泽物体需要将我们的掩码算法扩展到考虑此类物体作为视图相关效果可见性的函数。由于LFS和LB之间的边界显示出平滑过渡，如图12所示，扩展掩码区域也应处理非朗伯场景。我们也没有与RO方法进行直接比较。尽管根据我们在图2中的分析，RO在9和12cpd下表现中等更好，但这种质量改进以显著的计算速度损失为代价。值得注意的是，RO的渲染速度据报道为512×512显示分辨率下5FPS[35]，而我们算法的性能时间在1200×1200显示分辨率下快于60FPS。此外，没有方法能在12cpd下正确触发调节，因此我们得出结论，注视 contingent LFS是一种合适的方法，提供与RO相似的质量，但计算速度快得多。尽管我们期望在不显著降低质量的情况下获得性能增益，但我们将此比较留待未来工作。我们还相信我们的策略可以成功用于结合RO和LB技术，但这需要进一步研究。

## 12 结论

在本文中，我们开发了线性混合和光场合成的混合分解框架，实现了多层光场显示器中的实时渲染和高保真重建。我们的感知实验和SSIM分析为不同分解算法产生的视觉质量提供了更深入的见解。特别地，我们表明对于纹理表面，LB和LFS在低到中空间频率下不可区分，并且LB在高空间频率下更接近 ground truth。对于遮挡边界，LB在低亮度对比度边缘而非高对比度边缘失败，这似乎反直觉，但这是在边缘两侧聚焦和散焦图案加法组合的结果。我们还表明，对于足够大离心率下的表面，当HVS敏感度显著下降时，这些遮挡条件可以进一步放宽。为了应用我们的选择性优化策略，我们开发了LB和LFS的统一优化框架。我们用两层多平面显示器测试了我们的优化渲染策略，并验证了1200×1200分辨率、9个视点下60Hz的渲染时间。

虽然我们的算法专注于加法光场显示器，但我们的混合策略可能扩展到乘法光场显示器，因为它可以在对数下用加法光场合成来表述[23]。因此，研究乘法架构中的简单分解规则并与光场合成算法整合将是一个有趣的课题。由于LB在遮挡周围的主要伪影源于我们显示器的加法性质，研究乘法显示器中的边缘伪影将在自适应光场显示器中产生有趣的感知见解。

动态场景优化算法的感知评估可能是未来工作的另一个有趣课题。尽管线性混合的不正确边界在静态场景中清晰可见，但在运动模糊下伪影是否明显尚不清楚。因此，研究交互和动态场景中伪影的感知可以提供额外的计算收益。

## 致谢

作者感谢Oliver Mercier的有益讨论。该项目得到Fraunhofer和Max Planck合作计划以及德国研究创新协议（PFI）的支持。该项目还获得了欧盟Horizon 2020研究和创新计划资助，根据Marie Skłodowska-Curie资助协议No 642841（DISTRO）以及欧洲研究理事会（ERC）（资助协议No 804226/PERDY）。该项目部分由波兰国家科学中心资助（决定编号DEC-2013/09/B/ST6/02270）。

## 参考文献

[1] V. K. Adhikarla, M. Vinkler, D. Sumin, R. Mantiuk, K. Myszkowski, H.-P. Seidel, and P. Didyk. Towards a quality metric for dense light fields. In Proceedings of the IEEE Conf. on Computer Vision and Pattern Recognition (CVPR), 2017.

[2] K. Akeley, S. J. Watt, A. R. Girshick, and M. S. Banks. A stereo display prototype with multiple focal distances. ACM Transactions on Graphics, 23(3):804, aug 2004.

[3] K. Aksit, W. Lopes, J. Kim, P. Shirley, and D. Luebke. Near-eye varifocal augmented reality display using see-through screens. ACM Transactions on Graphics, 36(6):1–13, nov 2017.

[4] A. Andersen. Simultaneous Algebraic Reconstruction Technique (SART): A superior implementation of the ART algorithm. Ultrasonic Imaging, 6(1):81–94, jan 1984.

[5] M. S. Banks, D. M. Hoffman, J. Kim, and G. Wetzstein. 3D Displays. Annual Review of Vision Science, 2(1):397–435, 2016.

[6] S. A. Cholewiak, G. D. Love, P. P. Srinivasan, R. Ng, and M. S. Banks. Chromablur: Rendering chromatic eye aberration improves accommodation and realism. ACM Trans. Graph., 36(6):210:1–210:12, Nov. 2017.

[7] T. F. Coleman and Y. Li. A Reflective Newton Method for Minimizing a Quadratic Function Subject to Bounds on Some of the Variables. SIAM Journal on Optimization, 6(4):1040–1058, nov 1996.

[8] D. Dunn, C. Tippets, K. Torell, P. Kellnhofer, K. Aksit, P. Didyk, K. Myszkowski, D. Luebke, and H. Fuchs. Wide Field Of View Varifocal Near-Eye Display Using See-Through Deformable Membrane Mirrors. IEEE Transactions on Visualization and Computer Graphics, 23(4):1322–1331, apr 2017.

[9] A. S. Glassner. Space-time ray tracing for animation. IEEE Computer Graphics and Applications, (2):60–61, 1988.

[10] B. Guenter, M. Finch, S. Drucker, D. Tan, and J. Snyder. Foveated 3D graphics. ACM Transactions on Graphics, 31(6):1, nov 2012.

[11] F. Heide, G. Wetzstein, R. Raskar, and W. Heidrich. Adaptive image synthesis for compressive displays. ACM Transactions on Graphics, 32(4):1, jul 2013.

[12] X. Hu and H. Hua. High-resolution optical see-through multi-focal-plane head-mounted display using freeform optics. Optics express, 22(11):13896–903, 2014.

[13] H. Hua. Enabling Focus Cues in Head-Mounted Displays. Proceedings of the IEEE, 105(5):805–824, may 2017.

[14] H. Hua and B. Javidi. A 3D integral imaging optical see-through head-mounted display. Optics Express, 22(11):13484, jun 2014.

[15] F.-C. Huang, K. Chen, and G. Wetzstein. The light field stereoscope. ACM Transactions on Graphics, 34(4):60:1–60:12, jul 2015.

[16] F.-C. Huang, D. Luebke, and G. Wetzstein. The light field stereoscope. In ACM SIGGRAPH 2015 Emerging Technologies on - SIGGRAPH '15, pages 1–1, New York, New York, USA, 2015. ACM Press.

[17] R. Konrad, N. Padmanaban, K. Molner, E. A. Cooper, and G. Wetzstein. Accommodation-invariant computational near-eye displays. ACM Transactions on Graphics, 36(4):1–12, jul 2017.

[18] G.-A. Koulieris, B. Bui, M. S. Banks, and G. Drettakis. Accommodation and Comfort in Head-Mounted Displays. ACM Transactions on Graphics, 36(4):1–11, 2017.

[19] G. Kramida. Resolving the Vergence-Accommodation Conflict in Head-Mounted Displays. IEEE Transactions on Visualization and Computer Graphics, 22(7):1912–1931, jul 2016.

[20] M. Kumar, J. Klingner, R. Puranik, T. Winograd, and A. Paepcke. Improving the accuracy of gaze input for interaction. In Proceedings of the 2008 Symposium on Eye Tracking Research & Applications, ETRA '08, pages 65–68, New York, NY, USA, 2008. ACM.

[21] M. Lambooij, W. IJsselsteijn, M. Fortuin, and I. Heynderickx. Visual Discomfort and Visual Fatigue of Stereoscopic Displays: A Review. Journal of Imaging Science and Technology, 53(3):030201, 2009.

[22] D. Lanman and D. Luebke. Near-eye light field displays. ACM Transactions on Graphics, 32(6):1–10, nov 2013.

[23] D. Lanman, G. Wetzstein, M. Hirsch, W. Heidrich, and R. Raskar. Polarization fields. ACM Transactions on Graphics, 30(6):1, dec 2011.

[24] S. Lee, J. Cho, B. Lee, Y. Jo, C. Jang, D. Kim, and B. Lee. Foveated Retinal Optimization for See-through Near-Eye Multi-Layer Displays (Invited Paper). IEEE Access, 4(c):1–1, 2017.

[25] S. Lee, C. Jang, S. Moon, J. Cho, and B. Lee. Additive light field displays. ACM Transactions on Graphics, 35(4):1–13, jul 2016.

[26] G. Legge and J. Foley. Contrast masking in human vision. Journal of the Optical Society of America, 70(12):1458–1471, 1980.

[27] A. Levin and F. Durand. Linear view synthesis using a dimensionality gap light field prior. In 2010 IEEE Computer Society Conference on Computer Vision and Pattern Recognition, pages 1831–1838. IEEE, jun 2010.

[28] G. D. Love, D. M. Hoffman, P. J. W. Hands, J. Gao, A. K. Kirby, and M. S. Banks. High-speed switchable lens enables the development of a volumetric stereoscopic display. Optics express, 17(18):15716–25, 2009.

[29] K. J. MacKenzie, D. M. Hoffman, and S. J. Watt. Accommodation to multiple-focal-plane displays: Implications for improving stereoscopic displays and for accommodation control. Journal of Vision, 10(8):22–22, jul 2010.

[30] A. Maimone and H. Fuchs. Computational augmented reality eyeglasses. In 2013 IEEE International Symposium on Mixed and Augmented Reality (ISMAR), number October, pages 29–38. IEEE, oct 2013.

[31] A. Maimone, A. Georgiou, and J. S. Kollin. Holographic Near-Eye Displays for Virtual and Augmented Reality. ACM Transactions on Graphics, 36(4):1–16, 2017.

[32] R. Mantiuk, K. J. Kim, A. G. Rempel, and W. Heidrich. Hdr-vdp-2: A calibrated visual metric for visibility and quality predictions in all luminance conditions. ACM Trans. Graph., 30(4):40:1–40:14, July 2011.

[33] S. Mathews and P. B. Kruger. Spatiotemporal transfer function of human accommodation. Vision Research, 34(15):1965–1980, aug 1994.

[34] N. Matsuda, A. Fix, and D. Lanman. Focal surface displays. ACM Transactions on Graphics, 36(4):1–14, 2017.

[35] O. Mercier, Y. Sulai, K. Mackenzie, M. Zannoli, J. Hillis, D. Nowrouzezahrai, and D. Lanman. Fast gaze-contingent optimal decompositions for multifocal displays. ACM Transactions on Graphics, 36(6):1–15, 2017.

[36] S. Moon, C.-K. Lee, D. Lee, C. Jang, and B. Lee. Layered Display with Accommodation Cue using Scattering Polarizers. IEEE Journal of Selected Topics in Signal Processing, 4553(c):1–1, 2017.

[37] R. Narain, R. A. Albert, A. Bulbul, G. J. Ward, M. S. Banks, and J. F. O'Brien. Optimal presentation of imagery with focus cues on multi-plane displays. ACM Transactions on Graphics, 34(4):59:1–59:12, 2015.

[38] A. Patney, M. Salvi, J. Kim, A. Kaplanyan, C. Wyman, N. Benty, D. Luebke, and A. Lefohn. Towards foveated rendering for gaze-tracked virtual reality. ACM Transactions on Graphics, 35(6):1–12, 2016.

[39] S. Ravikumar, K. Akeley, and M. S. Banks. Creating effective focus cues in multi-plane 3D displays. Optics Express, 19(21):20940, 2011.

[40] Q. Sun, F.-C. Huang, J. Kim, L.-Y. Wei, D. Luebke, and A. Kaufman. Perceptually-guided foveation for light field displays. ACM Transactions on Graphics, 36(6):1–13, nov 2017.

[41] N. T. Swafford, J. A. Iglesias-Guitian, C. Koniaris, B. Moon, D. Cosker, and K. Mitchell. User, metric, and computational evaluation of foveated rendering methods. In Proceedings of the ACM Symposium on Applied Perception, SAP '16, pages 7–14, 2016.

[42] Z. Wang, A. C. Bovik, H. R. Sheikh, and E. P. Simoncelli. Image quality assessment: from error visibility to structural similarity. IEEE Transactions on Image Processing, 13(4):600–612, April 2004.

[43] A. B. Watson and A. J. Ahumada. Blur clarified: A review and synthesis of blur discrimination. Journal of Vision, 11(5):10, 2011.

[44] A. B. Watson and D. G. Pelli. Quest: A Bayesian adaptive psychometric method. Perception & Psychophysics, 33(2):113–120, Mar 1983.

[45] G. Wetzstein, D. Lanman, W. Heidrich, and R. Raskar. Layered 3D. ACM Transactions on Graphics, 30(4):1, jul 2011.

[46] K. Wolski, D. Giunchi, N. Ye, P. Didyk, K. Myszkowski, R. Mantiuk, H.-P. Seidel, A. Steed, and R. K. Mantiuk. Dataset and metrics for predicting local visible differences. ACM Transactions on Graphics (TOG), 37(5):172, 2018.

[47] H.-J. Yeom, H.-J. Kim, S.-B. Kim, H. Zhang, B. Li, Y.-M. Ji, S.-H. Kim, and J.-H. Park. 3D holographic head mounted display using holographic optical elements with astigmatism aberration compensation. Optics Express, 23(25):32025, 2015.

[48] M. Zannoli, G. D. Love, R. Narain, and M. S. Banks. Blur and the perception of depth at occlusions. Journal of Vision.

---
:::