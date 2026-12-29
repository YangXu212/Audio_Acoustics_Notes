[![音频声学课程笔记 · Audio Acoustics Lecture Notes · 南京大学 2024 年春季学期](assets/cover.png)](Audio_Acoustics_Notes.pdf)

<p align="center">
  <strong><a href="Audio_Acoustics_Notes.pdf">在线阅读</a></strong>　·　
  <a href="https://github.com/YangXu212/Audio_Acoustics_Notes/raw/refs/heads/main/Audio_Acoustics_Notes.pdf">下载 PDF</a>　·　
  <a href="main.tex">LaTeX 主文件</a>　·　
  <a href="figures/">插图源码</a>
</p>

大三下学期，我在南京大学修读了卢晶老师的《音频声学》。这份笔记从当时的手写记录整理而来，保留了课堂上逐步展开的公式推导和随堂批注，并参照课件补全了算法框图和部分证明。

封面画的是八个传声器等距排成一列时的[波束方向图](figures/cover.tex)。正前方的声音同时到达各个传声器，叠加后响应最强。声音从侧面传来时，各通道之间的时延会让信号在某些角度相互抵消。第 5 章讨论怎样利用这些时延增强指定方向的声音，第 6 章则从录音中的时延反推声源方向。

## 章节索引

全书 60 页，含 1 页封面、3 页目录和 56 页正文。下表按 PDF 文件页码标注，正文页脚从第 1 页重新编号。点击章名可查看对应的 LaTeX 源码。

| 章节 | 主要内容 | PDF 页 | 手写页 |
| :--- | :--- | ---: | ---: |
| [第 0 章　绪论与前置知识](chapters/ch00_intro.tex) | 线性代数、声学基础、数字信号处理、随机过程 | 5–11 | 2–8 |
| [第 1 章　正交变换](chapters/ch01_transforms.tex) | 信号空间、K–L 变换、从一阶自回归模型推导 DCT | 12–17 | 8–15 |
| [第 2 章　功率谱分析](chapters/ch02_psd.tex) | 周期图、Welch 法、Yule–Walker 方程、线性预测 | 18–23 | 15–19 |
| [第 3 章　时频分析](chapters/ch03_timefreq.tex) | STFT、滤波器组、完美重构、小波与多分辨率分析 | 24–31 | 19–26 |
| [第 4 章　维纳滤波与自适应滤波](chapters/ch04_wiener_adapt.tex) | 最小二乘、系统辨识、LMS 与频域块自适应滤波 | 32–39 | 26–34 |
| [第 5 章　传声器阵列与波束形成](chapters/ch05_array_beam.tex) | 延时求和、MVDR、宽带波束形成、广义旁瓣相消器 | 40–52 | 35–53 |
| [第 6 章　声源定位](chapters/ch06_localization.tex) | GCC-PHAT、SRP-PHAT、MUSIC、ESPRIT 与球阵列 | 53–60 | 53–60 |

## 从问题入手

- **分帧做完频谱分析，怎样把波形拼回去？** 第 3.1.2 节从移位窗函数的叠加推导 [COLA 重构条件](chapters/ch03_timefreq.tex#L27)，见 PDF 第 24–25 页。
- **怎样让滤波器跟踪变化的声学路径？** 第 4 章从[系统辨识](chapters/ch04_wiener_adapt.tex#L13)出发，逐步推到 [LMS 的逐样本更新](chapters/ch04_wiener_adapt.tex#L241)和[频域块处理](chapters/ch04_wiener_adapt.tex#L266)，见 PDF 第 32、37–39 页。
- **波束越窄越好吗？** 第 5.2.5 节比较[指向性与白噪声增益](chapters/ch05_array_beam.tex#L263)。PDF 第 47 页的图 5.4 展示了超指向波束在低频放大传声器自噪声的代价。
- **如何用两支传声器估计声音的入射角？** 第 6.2.1 节从互相关峰值推导时延估计，再说明 [GCC-PHAT 的相位加权](chapters/ch06_localization.tex#L27)，见 PDF 第 53–54 页。

## 本地编译

使用包含中文支持和 Fandol 字体的 TeX Live。正文的 15 幅插图和封面方向图均由 TikZ 或 PGFPlots 绘制。下载完整仓库后，在根目录依次运行以下命令。

```sh
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```

输出文件为 `main.pdf`。多轮编译用于更新目录、书签和交叉引用。排版样式与数学宏集中在 [preamble.tex](preamble.tex)，各章可在 [chapters/](chapters/) 中独立修改。更新仓库中的阅读版时，将编译结果另存为 `Audio_Acoustics_Notes.pdf`。

## 来源与勘误

课程由南京大学声学研究所卢晶老师讲授。这份个人笔记由 [Yang Xu](https://github.com/YangXu212) 整理，供学习交流，不代表课程官方讲义。第 6 章末的球阵列声场分解与定位等拓展内容参照课程课件补充。仓库未附原始课件或手写扫描件。

如发现公式、图示或符号有误，欢迎在 [Issues](https://github.com/YangXu212/Audio_Acoustics_Notes/issues) 中注明章节、公式编号或 PDF 页码。
