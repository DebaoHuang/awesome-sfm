<h1 align="center">Awesome SfM</h1>

<p align="center">
  Browse <a href="#contents">papers</a>, <a href="#open-source-pipelines">software</a> and <a href="#5-benchmarks-and-evaluation">datasets</a> for structure from motion (SfM).
</p>

<p align="center">
  <strong>Structure-from-Motion from Classical Geometry to Feed-Forward Reconstruction:<br>A Review from the Photogrammetric Perspective</strong>
</p>

<p align="center">
  <a href="https://debaohuang.com/">Debao Huang</a> and <a href="https://u.osu.edu/qin.324/">Rongjun Qin</a><br>
  <em>Geo-spatial Information Science</em> (in press) &nbsp;·&nbsp; <a href="https://doi.org/10.1080/10095020.2026.2782226">10.1080/10095020.2026.2782226</a>
</p>

<a name="citation"></a>
<p align="center">
  <strong>Cite this review</strong> &nbsp;·&nbsp; <a href="citation/sfm-review.bib?raw=1">BibTeX</a> &nbsp;·&nbsp; <a href="citation/sfm-review.ris?raw=1" title="EndNote and Zotero">RIS</a>
</p>

<details>
<summary>Copy BibTeX</summary>

```bibtex
@article{huang2026sfmreview,
  author  = {Huang, Debao and Qin, Rongjun},
  title   = {{Structure-from-Motion from Classical Geometry to
              Feed-Forward Reconstruction: A Review from the
              Photogrammetric Perspective}},
  journal = {Geo-spatial Information Science},
  doi     = {10.1080/10095020.2026.2782226},
  note    = {In press}
}
```

</details>

[![Annual SfM publication counts and milestones from 1977 to March 2026.](assets/figure-1-sfm-history.png)](assets/figure-1-sfm-history.png?raw=1)

*Figure 1. SfM publications and milestones, 1977–March 2026.* [Full size](assets/figure-1-sfm-history.png?raw=1)

<details>
<summary>Explore 13 SfM milestones</summary>

| Year | Milestone |
| :--- | :--- |
| 1979 | [Structure-from-motion theorem](#sfm-theorem) · Ullman |
| 1981 | [RANSAC](#ransac) · Fischler & Bolles |
| 1981 | [Essential matrix](#essential-matrix) · Longuet-Higgins |
| 1992 | [Factorization method](#factorization) · Tomasi & Kanade |
| 1992 | Fundamental matrix · Faugeras and Hartley |
| 1999 | [SIFT](#sift) · Lowe |
| 1999 | [Bundle adjustment synthesis](#ba-synthesis) · Triggs et al. (workshop) |
| 2006 | [Photo Tourism](#photo-tourism) · Large-scale SfM |
| 2016 | [COLMAP](#colmap) · Incremental SfM |
| 2018 | [SuperPoint](#superpoint) · Learned features |
| 2020 | [SuperGlue](#superglue) · Learned matching |
| 2024 | [DUSt3R](#dust3r) · Pointmap regression |
| 2025 | [VGGT](#vggt) · Feed-forward 3D reconstruction |

The Web of Science topic search for “structure-from-motion” covers both methods and applications. The 2026 count includes January through March only.

</details>

## Contents

228 references · [Suggest a paper](#contributing)

1. **[Foundations and surveys](#1-foundations-and-surveys)**<br>
   [Geometry](#origins-and-geometric-foundations) · [Large-scale reconstruction](#large-scale-reconstruction) · [Surveys](#sfm-slam-and-reconstruction-surveys)

2. **[Classical SfM](#2-classical-sfm)**<br>
   [Matching](#21-feature-detection-and-matching) · [Calibration](#22-camera-calibration) · [Bundle adjustment](#bundle-adjustment-and-optimization) · [Software](#open-source-pipelines) · [Georeferencing](#24-georeferencing)

3. **[Learning in classical SfM](#3-learning-in-classical-sfm)**<br>
   [Features](#31-learned-feature-detection-and-matching) · [Pose estimation](#32-pose-estimation) · [Hybrid methods](#33-hybrid-sfm-and-learned-priors)

4. **[End-to-end and feed-forward SfM](#4-end-to-end-and-feed-forward-sfm)**<br>
   [Differentiable SfM](#41-end-to-end-differentiable-sfm) · [DUSt3R](#421-the-dust3r-family) · [VGGT](#422-the-vggt-family-and-related-models) · [SLAM](#dynamic-scenes-and-slam)

5. **[Benchmarks and evaluation](#5-benchmarks-and-evaluation)**<br>
   [Aerial and UAV](#photogrammetric-and-uav-benchmarks) · [Computer vision](#computer-vision-benchmarks) · [Accuracy](#accuracy-assessment-and-aerial-reconstruction)

6. **[Photogrammetric practice](#6-photogrammetric-practice)**<br>
   [Cross-view matching](#feature-matching-across-viewpoints) · [Sensor integration](#applications-and-sensor-integration) · [Applications](#reconstruction-and-downstream-applications)

7. **[Future research directions](#7-future-research-directions)**<br>
   [Scalability](#high-resolution-processing-and-scalability) · [Calibration](#camera-calibration-and-distortion-modeling) · [Georeferencing](#georeferencing-and-navigation-sensor-integration) · [Uncertainty](#uncertainty-quantification) · [Training data](#training-data-diversity) · [Evaluation](#evaluation-infrastructure)

## 1. Foundations and surveys

### Origins and geometric foundations

- **The Kinetic Depth Effect**<br>
  Wallach & O’Connell (1953). *Journal of Experimental Psychology* · [DOI](https://doi.org/10.1037/h0056880)

- **The Interpretation of Visual Motion**<br>
  Ullman (1977). *MIT, PhD thesis* · [Thesis](https://dspace.mit.edu/entities/publication/21e61f8c-f787-4e96-b17f-100b5ba3bfb5)

- <a name="sfm-theorem"></a>**The Interpretation of Structure from Motion**<br>
  Ullman (1979). *Proceedings of the Royal Society B* · [DOI](https://doi.org/10.1098/rspb.1979.0006)

- **Structure from Motion: Origins and Originality**<br>
  Granshaw (2018). *The Photogrammetric Record* · [DOI](https://doi.org/10.1111/phor.12237)

- <a name="essential-matrix"></a>**A Computer Algorithm for Reconstructing a Scene from Two Projections**<br>
  Longuet-Higgins (1981). *Nature* · [DOI](https://doi.org/10.1038/293133a0)

- <a name="factorization"></a>**Shape and Motion from Image Streams under Orthography: A Factorization Method**<br>
  Tomasi & Kanade (1992). *IJCV* · [DOI](https://doi.org/10.1007/bf00129684)

- **In Defense of the Eight-Point Algorithm**<br>
  Hartley (1997). *IEEE TPAMI* · [DOI](https://doi.org/10.1109/34.601246)

- **Multiple View Geometry in Computer Vision**<br>
  Hartley & Zisserman (2003). *Cambridge University Press* · [DOI](https://doi.org/10.1017/cbo9780511811685) · [Project](https://www.robots.ox.ac.uk/~vgg/hzbook/index.html)

- <a name="ba-synthesis"></a>**Bundle Adjustment—a Modern Synthesis**<br>
  Triggs et al. (2000). *Vision Algorithms* · [DOI](https://doi.org/10.1007/3-540-44480-7_21)

### Large-scale reconstruction

- <a name="photo-tourism"></a>**Photo Tourism: Exploring Photo Collections in 3D**<br>
  Snavely et al. (2006). *SIGGRAPH* · [DOI](https://doi.org/10.1145/1179352.1141964) · [Project](https://phototour.cs.washington.edu/) · [Data](https://phototour.cs.washington.edu/datasets/)

- **Bundler** · Modeling the World from Internet Photo Collections<br>
  Snavely et al. (2008). *IJCV* · [DOI](https://doi.org/10.1007/s11263-007-0107-3) · [Project](https://www.cs.cornell.edu/~snavely/bundler/) · [Code](https://github.com/snavely/bundler_sfm)

- **Building Rome in a Day**<br>
  Agarwal et al. (2011). *Communications of the ACM* · [DOI](https://doi.org/10.1145/2001269.2001293) · [Project](https://grail.cs.washington.edu/rome/)

### SfM, SLAM and reconstruction surveys

- **A Survey of Structure from Motion**<br>
  Özyeşil et al. (2017). *Acta Numerica* · [DOI](https://doi.org/10.1017/s096249291700006x)

- **A Taxonomy of Structure from Motion Methods**<br>
  Arrigoni (2025). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.2505.15814) · [arXiv](https://arxiv.org/abs/2505.15814)

- **Efficient Structure from Motion for Large-Scale UAV Images: A Review and a Comparison of SfM Tools**<br>
  Jiang et al. (2020). *ISPRS J. Photogramm. Remote Sens.* · [DOI](https://doi.org/10.1016/j.isprsjprs.2020.04.016)

- **Structure from Motion Photogrammetry in Forestry: A Review**<br>
  Iglhaut et al. (2019). *Current Forestry Reports* · [DOI](https://doi.org/10.1007/s40725-019-00094-3)

- **Applications of Structure from Motion: A Survey**<br>
  Wei et al. (2013). *Journal of Zhejiang University SCIENCE C* · [DOI](https://doi.org/10.1631/jzus.cide1302)

- **A Comprehensive Survey of Visual SLAM Algorithms**<br>
  Macario Barros et al. (2022). *Robotics* · [DOI](https://doi.org/10.3390/robotics11010024)

- **Visual SLAM Algorithms: A Survey from 2010 to 2016**<br>
  Taketomi et al. (2017). *IPSJ Transactions on Computer Vision and Applications* · [DOI](https://doi.org/10.1186/s41074-017-0027-2)

- **Past, Present, and Future of Simultaneous Localization and Mapping: Toward the Robust-Perception Age**<br>
  Cadena et al. (2016). *IEEE Transactions on Robotics* · [DOI](https://doi.org/10.1109/tro.2016.2624754)

- **Advances in Feed-Forward 3D Reconstruction and View Synthesis: A Survey**<br>
  Zhang et al. (2025). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.2507.14501) · [arXiv](https://arxiv.org/abs/2507.14501) · [Project](https://fnzhan.com/projects/Feed-Forward-3D) · [Reading list](https://github.com/Inception3D/awesome-Feedforward-3D-and-NVS)

- **Review of Feed-Forward 3D Reconstruction: From DUSt3R to VGGT**<br>
  Zhang et al. (2025). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.2507.08448) · [arXiv](https://arxiv.org/abs/2507.08448)

[↑ Contents](#contents)

## 2. Classical SfM

### 2.1 Feature detection and matching

#### Point features and local descriptors

- **Harris** · A Combined Corner and Edge Detector<br>
  Harris & Stephens (1988). *Alvey Vision Conference* · [DOI](https://doi.org/10.5244/C.2.23)

- <a name="sift"></a>**SIFT** · Object Recognition from Local Scale-Invariant Features<br>
  Lowe (1999). *ICCV* · [DOI](https://doi.org/10.1109/iccv.1999.790410) · [Project](https://www.cs.ubc.ca/~lowe/keypoints/)

- **SIFT** · Distinctive Image Features from Scale-Invariant Keypoints<br>
  Lowe (2004). *IJCV* · [DOI](https://doi.org/10.1023/b:visi.0000029664.99615.94) · [Project](https://www.cs.ubc.ca/~lowe/keypoints/)

- **SURF: Speeded up Robust Features**<br>
  Bay et al. (2006). *ECCV* · [DOI](https://doi.org/10.1007/11744023_32) · [Project](https://people.ee.ethz.ch/~surf/download_ac.html) · [Code](https://github.com/herbertbay/SURF)

- **FAST** · Machine Learning for High-Speed Corner Detection<br>
  Rosten & Drummond (2006). *ECCV* · [DOI](https://doi.org/10.1007/11744023_34) · [Project](https://www.edwardrosten.com/work/fast.html)

- **BRIEF: Binary Robust Independent Elementary Features**<br>
  Calonder et al. (2010). *ECCV* · [DOI](https://doi.org/10.1007/978-3-642-15561-1_56)

- **ORB: An Efficient Alternative to SIFT or SURF**<br>
  Rublee et al. (2011). *ICCV* · [DOI](https://doi.org/10.1109/iccv.2011.6126544)

- **BRISK: Binary Robust Invariant Scalable Keypoints**<br>
  Leutenegger et al. (2011). *ICCV* · [DOI](https://doi.org/10.1109/iccv.2011.6126542) · [Code](https://github.com/ethz-mrl/brisk)

- **KAZE Features**<br>
  Alcantarilla et al. (2012). *ECCV* · [DOI](https://doi.org/10.1007/978-3-642-33783-3_16) · [Code](https://github.com/pablofdezalc/kaze)

- **Fast Explicit Diffusion for Accelerated Features in Nonlinear Scale Spaces**<br>
  Alcantarilla et al. (2013). *BMVC* · [DOI](https://doi.org/10.5244/c.27.13) · [Code](https://github.com/pablofdezalc/akaze)

- **A Performance Evaluation of Local Descriptors**<br>
  Mikolajczyk & Schmid (2005). *IEEE TPAMI* · [DOI](https://doi.org/10.1109/tpami.2005.188) · [Data](https://www.robots.ox.ac.uk/~vgg/research/affine/index.html)

#### Lines and planes

- **LSD: A Fast Line Segment Detector with a False Detection Control**<br>
  Von Gioi et al. (2010). *IEEE TPAMI* · [DOI](https://doi.org/10.1109/tpami.2008.300) · [Implementation](https://www.ipol.im/pub/art/2012/gjmr-lsd/)

- **Structure-from-Motion Using Lines: Representation, Triangulation, and Bundle Adjustment**<br>
  Bartoli & Sturm (2005). *CVIU* · [DOI](https://doi.org/10.1016/j.cviu.2005.06.001)

- **Line-Based Structure from Motion for Urban Environments**<br>
  Schindler et al. (2006). *3DPVT* · [DOI](https://doi.org/10.1109/3dpvt.2006.90)

- **Robust Plane-Based Structure from Motion**<br>
  Zhou et al. (2012). *CVPR* · [DOI](https://doi.org/10.1109/cvpr.2012.6247837)

- **Locally Planar Patch Features for Real-Time Structure from Motion**<br>
  Molton et al. (2004). *BMVC* · [DOI](https://doi.org/10.5244/c.18.90)

- **Motion and Structure from Motion in a Piecewise Planar Environment**<br>
  Faugeras & Lustman (1988). *IJPRAI* · [DOI](https://doi.org/10.1142/s0218001488000285)

- **LIMAP** · 3D Line Mapping Revisited<br>
  Liu et al. (2023). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52729.2023.02054) · [Code](https://github.com/cvg/limap) · [Docs](https://b1ueber2y.me/projects/LIMAP/docs/index.html)

#### Image pair selection and view graphs

- **Scalable Recognition with a Vocabulary Tree**<br>
  Nistér & Stewenius (2006). *CVPR* · [DOI](https://doi.org/10.1109/cvpr.2006.264)

- **Object Retrieval with Large Vocabularies and Fast Spatial Matching**<br>
  Philbin et al. (2007). *CVPR* · [DOI](https://doi.org/10.1109/cvpr.2007.383172)

- **NetVLAD: CNN Architecture for Weakly Supervised Place Recognition**<br>
  Arandjelović et al. (2016). *CVPR* · [DOI](https://doi.org/10.1109/cvpr.2016.572) · [Project](https://www.di.ens.fr/willow/research/netvlad/) · [Code](https://github.com/Relja/netvlad)

- **GraphMatch: Efficient Large-Scale Graph Construction for Structure from Motion**<br>
  Cui et al. (2017). *3DV* · [DOI](https://doi.org/10.1109/3dv.2017.00028)

- **View-Graph Selection Framework for SfM**<br>
  Shah et al. (2018). *ECCV* · [DOI](https://doi.org/10.1007/978-3-030-01228-1_33)

- **Efficient SfM for Large-Scale UAV Images Based on Graph-Indexed BoW and Parallel-Constructed BA Optimization**<br>
  Liu et al. (2022). *Remote Sensing* · [DOI](https://doi.org/10.3390/rs14215619)

- **Graph-Based Consistent Matching for Structure-from-Motion**<br>
  Shen et al. (2016). *ECCV* · [DOI](https://doi.org/10.1007/978-3-319-46487-9_9)

### 2.2 Camera calibration

- **Decentred Lens-Systems**<br>
  Conrady (1919). *Monthly Notices of the Royal Astronomical Society* · [DOI](https://doi.org/10.1093/mnras/79.5.384)

- **Decentering Distortion of Lenses**<br>
  Brown (1966). *Photogrammetric Engineering* · [Record](https://ndlsearch.ndl.go.jp/books/R100000136-I1572543025370475904)

- **Close-Range Camera Calibration**<br>
  Brown (1971). *Photogrammetric Engineering* 37 (8), 855–866 · [Record](https://ndlsearch.ndl.go.jp/books/R100000136-I1570009749197360000)

- **Analytical Self-Calibration**<br>
  Kenefick, Gyer & Harp (1972). *Photogrammetric Engineering* 38 (11), 1117–1126 · [Archived PDF](https://web.archive.org/web/20240418013432/https://www.asprs.org/wp-content/uploads/pers/1972journal/nov/1972_nov_1117-1126.pdf)

- **Digital Camera Self-Calibration**<br>
  Fraser (1997). *ISPRS J. Photogramm. Remote Sens.* · [DOI](https://doi.org/10.1016/s0924-2716(97)00005-1)

- **A Flexible New Technique for Camera Calibration**<br>
  Zhang (2000). *IEEE TPAMI* · [DOI](https://doi.org/10.1109/34.888718) · [Project](https://www.microsoft.com/en-us/research/project/a-flexible-new-technique-for-camera-calibration-2/)

### 2.3 SfM reconstruction

#### Relative orientation, minimal solvers and initialization

- **A Rational Algebraic Formulation of the Problem of Relative Orientation**<br>
  Thompson (1959). *The Photogrammetric Record* · [DOI](https://doi.org/10.1111/j.1477-9730.1959.tb01267.x)

- **An Efficient Solution to the Five-Point Relative Pose Problem**<br>
  Nistér (2004). *IEEE TPAMI* · [DOI](https://doi.org/10.1109/tpami.2004.17)

- <a name="ransac"></a>**RANSAC** · Random Sample Consensus: A Paradigm for Model Fitting with Applications to Image Analysis and Automated Cartography<br>
  Fischler & Bolles (1981). *Communications of the ACM* · [DOI](https://doi.org/10.1145/358669.358692)

- **Complete Solution Classification for the Perspective-Three-Point Problem**<br>
  Gao et al. (2003). *IEEE TPAMI* · [DOI](https://doi.org/10.1109/tpami.2003.1217599)

- **An Analytic Solution for the Perspective 4-Point Problem**<br>
  Horaud et al. (1989). *Computer Vision, Graphics, and Image Processing* · [DOI](https://doi.org/10.1016/0734-189x(89)90052-2)

- **EPnP: An Accurate O(n) Solution to the PnP Problem**<br>
  Lepetit et al. (2009). *IJCV* · [DOI](https://doi.org/10.1007/s11263-008-0152-6) · [Project](https://www.epfl.ch/labs/cvlab/software/multi-view-stereo/epnp/) · [Code](https://github.com/cvlab-epfl/EPnP)

- **A Robust O(n) Solution to the Perspective-n-Point Problem**<br>
  Li et al. (2012). *IEEE TPAMI* · [DOI](https://doi.org/10.1109/tpami.2012.41)

- **Determining an Initial Image Pair for Fixing the Scale of a 3D Reconstruction from an Image Sequence**<br>
  Beder & Steffen (2006). *Pattern Recognition* · [DOI](https://doi.org/10.1007/11861898_66)

- **Camera triplets** · Revisiting Minimal Solver of Camera Triplets for Incremental Structure-from-Motion<br>
  Huang & Qin (2026a). *The Photogrammetric Record* · [DOI](https://doi.org/10.1111/phor.70041)

#### Incremental, global and hierarchical reconstruction

- **Towards Linear-Time Incremental Structure from Motion**<br>
  Wu (2013). *3DV* · [DOI](https://doi.org/10.1109/3dv.2013.25)

- **Scene Reconstruction and Visualization from Internet Photo Collections**<br>
  Snavely (2008). *University of Washington, PhD thesis* · [Thesis](https://grail.cs.washington.edu/wp-content/uploads/2015/10/SnavelyPhd.pdf)

- **Efficient and Robust Large-Scale Rotation Averaging**<br>
  Chatterjee & Govindu (2013). *ICCV* · [DOI](https://doi.org/10.1109/iccv.2013.70)

- **Robust Rotation and Translation Estimation in Multiview Reconstruction**<br>
  Martinec & Pajdla (2007). *CVPR* · [DOI](https://doi.org/10.1109/cvpr.2007.383115)

- **Global Fusion of Relative Motions for Robust, Accurate and Scalable Structure from Motion**<br>
  Moulon et al. (2013). *ICCV* · [DOI](https://doi.org/10.1109/iccv.2013.403)

- **Robust Global Translations with 1DSfM**<br>
  Wilson & Snavely (2014). *ECCV* · [DOI](https://doi.org/10.1007/978-3-319-10578-9_5) · [Project](https://www.cs.cornell.edu/projects/1dsfm/) · [Code](https://github.com/wilsonkl/SfM_Init)

- **Combining Two-View Constraints for Motion Estimation**<br>
  Govindu (2001). *CVPR* · [DOI](https://doi.org/10.1109/cvpr.2001.990963)

- **Global Structure-from-Motion by Similarity Averaging**<br>
  Cui & Tan (2015). *ICCV* · [DOI](https://doi.org/10.1109/iccv.2015.105)

- **GLOMAP** · Global Structure-from-Motion Revisited<br>
  Pan et al. (2024). *ECCV* · [DOI](https://doi.org/10.1007/978-3-031-73661-2_4) · [arXiv](https://arxiv.org/abs/2407.20219) · [Project](https://lpanaf.github.io/eccv24_glomap/) · [Code in COLMAP](https://github.com/colmap/colmap) · [Original code](https://github.com/colmap/glomap)

- **Improving the Efficiency of Hierarchical Structure-and-Motion**<br>
  Gherardi et al. (2010). *CVPR* · [DOI](https://doi.org/10.1109/cvpr.2010.5539782)

- **Structure-and-Motion Pipeline on a Hierarchical Cluster Tree**<br>
  Farenzena et al. (2009). *ICCV Workshops* · [DOI](https://doi.org/10.1109/iccvw.2009.5457435)

- **Efficient Structure from Motion by Graph Optimization**<br>
  Havlena et al. (2010). *ECCV* · [DOI](https://doi.org/10.1007/978-3-642-15552-9_8)

#### Bundle adjustment and optimization

- **The Bundle Adjustment – Progress and Prospects**<br>
  Brown (1976). *XIII ISPRS Congress* · [Paper](https://lear.inrialpes.fr/people/triggs/pubs/Brown-IAP76.pdf)

- **Observations and Least Squares**<br>
  Mikhail (1976). *IEP* · [Record](https://books.google.com/books/about/Observations_and_Least_Squares.html?id=Yx3vAAAAMAAJ)

- **Close-Range Photogrammetry and 3D Imaging**<br>
  Luhmann et al. (2023). *De Gruyter* · [DOI](https://doi.org/10.1515/9783111029672)

- **A Method for the Solution of Certain Non-Linear Problems in Least Squares**<br>
  Levenberg (1944). *Quarterly of Applied Mathematics* · [DOI](https://doi.org/10.1090/qam/10666)

- **An Algorithm for Least-Squares Estimation of Nonlinear Parameters**<br>
  Marquardt (1963). *Journal of the Society for Industrial and Applied Mathematics* · [DOI](https://doi.org/10.1137/0111030)

- **A Testing Procedure for Use in Geodetic Networks**<br>
  Baarda (1968). *Netherlands Geodetic Commission* · [DOI](https://doi.org/10.54419/t8w4sg)

- **Multi-camera SfM** · Constrained Bundle Adjustment for Structure from Motion Using Uncalibrated Multi-Camera Systems<br>
  Huang et al. (2022). *ISPRS Annals* · [DOI](https://doi.org/10.5194/isprs-annals-V-2-2022-17-2022)

- **Motion constraints** · Bundle Adjustment with Motion Constraints for Uncalibrated Multi-Camera Systems at the Ground Level<br>
  Huang et al. (2024). *ISPRS J. Photogramm. Remote Sens.* · [DOI](https://doi.org/10.1016/j.isprsjprs.2024.04.023) · [Video](https://www.youtube.com/watch?v=PZBTL2nrwWs)

- **Ceres Solver**<br>
  Agarwal et al. · [Website](https://ceres-solver.org/) · [Code](https://github.com/ceres-solver/ceres-solver) · [Docs](https://ceres-solver.github.io/ceres-solver/)

- **g2o: A General Framework for Graph Optimization**<br>
  Kümmerle et al. (2011). *ICRA* · [DOI](https://doi.org/10.1109/icra.2011.5979949) · [Code](https://github.com/RainerKuemmerle/g2o)

#### Open-source pipelines

- **AliceVision Meshroom**: An Open-Source 3D Reconstruction Pipeline<br>
  Griwodz et al. (2021). *ACM MMSys* · [Project](https://meshroom.org/) · [Code](https://github.com/alicevision/Meshroom) · [DOI](https://doi.org/10.1145/3458305.3478443)

- <a name="colmap"></a>**COLMAP**: Structure-from-Motion Revisited<br>
  Schönberger & Frahm (2016). *CVPR* · [Project](https://colmap.github.io/) · [Code](https://github.com/colmap/colmap) · [Data](https://colmap.github.io/datasets.html) · [DOI](https://doi.org/10.1109/cvpr.2016.445)

- **OpenMVG**: Open Multiple View Geometry<br>
  Moulon et al. (2017). *RRPR* · [Code](https://github.com/openMVG/openMVG) · [Docs](https://openmvg.readthedocs.io/en/latest/) · [DOI](https://doi.org/10.1007/978-3-319-56414-2_5)

- **ODM**: A Command Line Toolkit to Generate Maps, Point Clouds, 3D Models and DEMs from Drone, Balloon or Kite Images<br>
  OpenDroneMap contributors · [Project](https://opendronemap.org) · [Code](https://github.com/OpenDroneMap/ODM) · [Docs](https://docs.opendronemap.org/) · [DOI](https://doi.org/10.5281/zenodo.3940598)

- **OpenSfM**: An Open Source Structure from Motion Library<br>
  Mapillary · [Code](https://github.com/OpenSfM/OpenSfM) · [Mapillary archive](https://github.com/mapillary/OpenSfM) · [Docs](https://opensfm.org/docs/)

- **MicMac**: A Free, Open-Source Solution for Photogrammetry<br>
  Rupnik et al. (2017). *Open Geospatial Data, Software and Standards* · [Code](https://github.com/micmacIGN/micmac) · [Docs](https://github.com/micmacIGN/Documentation) · [DOI](https://doi.org/10.1186/s40965-017-0027-2)

#### Photogrammetric software and manuals

- **Agisoft Metashape User Manual: Professional Edition**<br>
  Agisoft LLC (2019) · [Software](https://www.agisoft.com/)

- **Pix4D Photogrammetry Software**<br>
  Pix4D SA · [Website](https://www.pix4d.com/)

- **DJI Terra**<br>
  DJI · [Website](https://enterprise.dji.com/dji-terra)

### 2.4 Georeferencing

#### Survey design and ground control

- **UAV Photogrammetry**<br>
  Eisenbeiß (2009). *ETH Zurich, PhD thesis* · [DOI](https://doi.org/10.3929/ETHZ-A-005939264)

- **Unmanned Aerial Systems for Photogrammetry and Remote Sensing: A Review**<br>
  Colomina & Molina (2014). *ISPRS J. Photogramm. Remote Sens.* · [DOI](https://doi.org/10.1016/j.isprsjprs.2014.02.013)

- **Optimising UAV Topographic Surveys Processed with Structure-from-Motion: Ground Control Quality, Quantity and Bundle Adjustment**<br>
  James et al. (2017). *Geomorphology* · [DOI](https://doi.org/10.1016/j.geomorph.2016.11.021)

- **Optimization of Ground Control Point (GCP) Configuration for Unmanned Aerial Vehicle (UAV) Survey Using Structure from Motion (SfM)**<br>
  Villanueva & Blanco (2019). *ISPRS Archives* · [DOI](https://doi.org/10.5194/isprs-archives-xlii-4-w12-167-2019)

- **Influences of the Ground Control Point (GCP) Configuration on the UAV-Derived Structure from Motion (SfM) in the Coastal Environment**<br>
  Luppichini et al. (2025). *Earth Science Informatics* · [DOI](https://doi.org/10.1007/s12145-024-01677-w)

- **UAV Photogrammetry Accuracy Assessment for Corridor Mapping Based on the Number and Distribution of Ground Control Points**<br>
  Ferrer-González et al. (2020). *Remote Sensing* · [DOI](https://doi.org/10.3390/rs12152447)

#### Direct georeferencing and kinematic positioning

- **Evaluating the Potential of Post-Processing Kinematic (PPK) Georeferencing for UAV-Based Structure-from-Motion (SfM) Photogrammetry and Surface Change Detection**<br>
  Zhang et al. (2019). *Earth Surface Dynamics* · [DOI](https://doi.org/10.5194/esurf-7-807-2019)

- **Accuracy Assessment of Real-Time Kinematics (RTK) Measurements on Unmanned Aerial Vehicles (UAV) for Direct Geo-Referencing**<br>
  Ekaso et al. (2020). *Geo-spatial Information Science* · [DOI](https://doi.org/10.1080/10095020.2019.1710437)

- **Enhancing Direct Georeferencing Using Real-Time Kinematic UAVs and Structure from Motion-Based Photogrammetry for Large-Scale Infrastructure**<br>
  Han & Han (2024). *Drones* · [DOI](https://doi.org/10.3390/drones8120736)

- **Accuracy Assessment of Post‐processing Kinematic Georeferencing Based on Uncrewed Aerial Vehicle‐based Structures from Motion Multi‐view Stereo Photogrammetry**<br>
  Hayamizu & Nakata (2024). *Geographical Research* · [DOI](https://doi.org/10.1111/1745-5871.12624)

[↑ Contents](#contents)

## 3. Learning in classical SfM

### 3.1 Learned feature detection and matching

#### Local features and descriptors

- **TILDE: A Temporally Invariant Learned Detector**<br>
  Verdie et al. (2015). *CVPR* · [DOI](https://doi.org/10.1109/cvpr.2015.7299165) · [Project](https://www.epfl.ch/labs/cvlab/research/descriptors-and-keypoints/research-tilde/) · [Code](https://github.com/vcg-uvic/TILDE)

- **Discriminative Learning of Deep Convolutional Feature Point Descriptors**<br>
  Simo-Serra et al. (2015). *ICCV* · [DOI](https://doi.org/10.1109/iccv.2015.22)

- **LIFT: Learned Invariant Feature Transform**<br>
  Yi et al. (2016). *ECCV* · [DOI](https://doi.org/10.1007/978-3-319-46466-4_28) · [Code](https://github.com/cvlab-epfl/LIFT)

- <a name="superpoint"></a>**SuperPoint: Self-Supervised Interest Point Detection and Description**<br>
  DeTone et al. (2018). *CVPR Workshops* · [DOI](https://doi.org/10.1109/cvprw.2018.00060) · [Code](https://github.com/magicleap/SuperPointPretrainedNetwork)

- **LF-Net: Learning Local Features from Images**<br>
  Ono et al. (2018). *NeurIPS* · [Paper](https://papers.nips.cc/paper_files/paper/2018/hash/f5496252609c43eb8a3d147ab9b9c006-Abstract.html) · [Code](https://github.com/vcg-uvic/lf-net-release)

- **D2-Net: A Trainable CNN for Joint Description and Detection of Local Features**<br>
  Dusmanu et al. (2019). *CVPR* · [DOI](https://doi.org/10.1109/cvpr.2019.00828) · [Code](https://github.com/mihaidusmanu/d2-net)

- **R2D2: Reliable and Repeatable Detector and Descriptor**<br>
  Revaud et al. (2019). *NeurIPS* · [Paper](https://papers.nips.cc/paper_files/paper/2019/hash/3198dfd0aef271d22f7bcddd6f12f5cb-Abstract.html) · [Code](https://github.com/naver/r2d2)

- **ASLFeat: Learning Local Features of Accurate Shape and Localization**<br>
  Luo et al. (2020). *CVPR* · [DOI](https://doi.org/10.1109/cvpr42600.2020.00662) · [Code](https://github.com/lzx551402/ASLFeat)

- **ALIKED: A Lighter Keypoint and Descriptor Extraction Network via Deformable Transformation**<br>
  Zhao et al. (2023). *IEEE TIM* · [DOI](https://doi.org/10.1109/tim.2023.3271000) · [Code](https://github.com/Shiaoming/ALIKED)

- **DISK: Learning Local Features with Policy Gradient**<br>
  Tyszkiewicz et al. (2020). *NeurIPS* · [Paper](https://papers.nips.cc/paper/2020/hash/a42a596fc71e17828440030074d15e74-Abstract.html) · [Code](https://github.com/cvlab-epfl/disk)

- **XFeat: Accelerated Features for Lightweight Image Matching**<br>
  Potje et al. (2024). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52733.2024.00259) · [Code](https://github.com/verlab/accelerated_features)

- **RDD: Robust Feature Detector and Descriptor Using Deformable Transformer**<br>
  Chen et al. (2025). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52734.2025.00599) · [arXiv](https://arxiv.org/abs/2505.08013) · [Project](https://xtcpete.github.io/rdd/) · [Code](https://github.com/xtcpete/rdd) · [Training data](https://huggingface.co/datasets/xtcpete/air_ground)

#### Attention and visual representations

- **Attention Is All You Need**<br>
  Vaswani et al. (2017). *NeurIPS* · [Paper](https://papers.nips.cc/paper/2017/hash/3f5ee243547dee91fbd053c1c4a845aa-Abstract.html) · [Tensor2Tensor](https://github.com/tensorflow/tensor2tensor)

- **QuadTree Attention for Vision Transformers**<br>
  Tang et al. (2022). *ICLR* · [Paper](https://openreview.net/forum?id=fR-EnKWL_Zb) · [Code](https://github.com/Tangshitao/QuadTreeAttention)

- **DINOv2: Learning Robust Visual Features without Supervision**<br>
  Oquab et al. (2023). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.2304.07193) · [arXiv](https://arxiv.org/abs/2304.07193) · [Project](https://dinov2.metademolab.com) · [Code](https://github.com/facebookresearch/dinov2)

#### Matching with sparse features

- <a name="superglue"></a>**SuperGlue: Learning Feature Matching with Graph Neural Networks**<br>
  Sarlin et al. (2020). *CVPR* · [DOI](https://doi.org/10.1109/cvpr42600.2020.00499) · [Project](https://psarlin.com/superglue) · [Code](https://github.com/magicleap/SuperGluePretrainedNetwork)

- **LightGlue: Local Feature Matching at Light Speed**<br>
  Lindenberger et al. (2023). *ICCV* · [DOI](https://doi.org/10.1109/iccv51070.2023.01616) · [Code](https://github.com/cvg/LightGlue) · [Demo](https://huggingface.co/spaces/ETH-CVG/LightGlue)

- **OmniGlue: Generalizable Feature Matching with Foundation Model Guidance**<br>
  Jiang et al. (2024). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52733.2024.01878) · [Project](https://hwjiang1510.github.io/OmniGlue) · [Code](https://github.com/google-research/omniglue)

#### Dense and semi-dense matching

- **Neighbourhood Consensus Networks**<br>
  Rocco et al. (2018). *NeurIPS* · [Paper](https://papers.nips.cc/paper_files/paper/2018/hash/8f7d807e1f53eff5f9efbe5cb81090fb-Abstract.html) · [Project](https://www.di.ens.fr/willow/research/ncnet/) · [Code](https://github.com/ignacio-rocco/ncnet)

- **Efficient Neighbourhood Consensus Networks via Submanifold Sparse Convolutions**<br>
  Rocco et al. (2020). *ECCV* · [DOI](https://doi.org/10.1007/978-3-030-58545-7_35) · [Code](https://github.com/ignacio-rocco/sparse-ncnet)

- **DualRC-Net** · Dual-Resolution Correspondence Networks<br>
  Li et al. (2020). *NeurIPS* · [Paper](https://papers.nips.cc/paper/2020/hash/c91591a8d461c2869b9f535ded3e213e-Abstract.html) · [Project](https://dualrcnet.active.vision/) · [Code](https://github.com/ActiveVisionLab/DualRC-Net)

- **LoFTR: Detector-Free Local Feature Matching with Transformers**<br>
  Sun et al. (2021). *CVPR* · [DOI](https://doi.org/10.1109/cvpr46437.2021.00881) · [Project](https://zju3dv.github.io/loftr/) · [Code](https://github.com/zju3dv/LoFTR)

- **ASpanFormer: Detector-Free Image Matching with Adaptive Span Transformer**<br>
  Chen et al. (2022). *ECCV* · [DOI](https://doi.org/10.1007/978-3-031-19824-3_2) · [Project](https://aspanformer.github.io/) · [Code](https://github.com/apple-aiml-research/ml-aspanformer)

- **Efficient LoFTR: Semi-Dense Local Feature Matching with Sparse-like Speed**<br>
  Wang et al. (2024). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52733.2024.02047) · [Project](https://zju3dv.github.io/efficientloftr) · [Code](https://github.com/zju3dv/EfficientLoFTR)

- **RoMa: Robust Dense Feature Matching**<br>
  Edstedt et al. (2024). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52733.2024.01871) · [Project](https://parskatt.github.io/RoMa/) · [Code](https://github.com/Parskatt/RoMa)

#### Reconstruction and visual disambiguation

- **Detector-Free SfM** · Detector-Free Structure from Motion<br>
  He et al. (2024). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52733.2024.02040) · [Project](https://zju3dv.github.io/DetectorFreeSfM/) · [Code](https://github.com/zju3dv/DetectorFreeSfM)

- **Doppelgangers: Learning to Disambiguate Images of Similar Structures**<br>
  Cai et al. (2023). *ICCV* · [DOI](https://doi.org/10.1109/iccv51070.2023.00010) · [Project](https://doppelgangers-3d.github.io/) · [Code](https://github.com/RuojinCai/doppelgangers)

- **Doppelgangers++: Improved Visual Disambiguation with Geometric 3D Features**<br>
  Xiangli et al. (2025). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52734.2025.02530) · [arXiv](https://arxiv.org/abs/2412.05826) · [Project](https://doppelgangers25.github.io/doppelgangers_plusplus/) · [Code](https://github.com/doppelgangers25/doppelgangers-plusplus)

### 3.2 Pose estimation

#### Absolute pose regression

- **PoseNet: A Convolutional Network for Real-Time 6-DOF Camera Relocalization**<br>
  Kendall et al. (2015). *ICCV* · [DOI](https://doi.org/10.1109/iccv.2015.336) · [arXiv](https://arxiv.org/abs/1505.07427) · [Code](https://github.com/alexgkendall/caffe-posenet)

- **Modelling Uncertainty in Deep Learning for Camera Relocalization**<br>
  Kendall & Cipolla (2016). *ICRA* · [DOI](https://doi.org/10.1109/icra.2016.7487679) · [arXiv](https://arxiv.org/abs/1509.05909)

- **Image-Based Localization Using LSTMs for Structured Feature Correlation**<br>
  Walch et al. (2017). *ICCV* · [DOI](https://doi.org/10.1109/iccv.2017.75) · [arXiv](https://arxiv.org/abs/1611.07890) · [TUM LSI data](https://github.com/NavVisResearch/NavVis-Indoor-Dataset)

- **Geometry-Aware Learning of Maps for Camera Localization**<br>
  Brahmbhatt et al. (2018). *CVPR* · [DOI](https://doi.org/10.1109/cvpr.2018.00277) · [Code](https://github.com/NVlabs/geomapnet)

- **Geometric Loss Functions for Camera Pose Regression with Deep Learning**<br>
  Kendall & Cipolla (2017). *CVPR* · [DOI](https://doi.org/10.1109/cvpr.2017.694) · [arXiv](https://arxiv.org/abs/1704.00390)

- **Understanding the Limitations of CNN-Based Absolute Camera Pose Regression**<br>
  Sattler et al. (2019). *CVPR* · [DOI](https://doi.org/10.1109/cvpr.2019.00342) · [Code](https://github.com/tsattler/understanding_apr) · [Data](https://github.com/tsattler/understanding_apr#datasets)

#### Relative pose regression

- **Relative Camera Pose Estimation Using Convolutional Neural Networks**<br>
  Melekhov et al. (2017). *ACIVS* · [DOI](https://doi.org/10.1007/978-3-319-70353-4_57)

- **RPNet: An End-to-End Network for Relative Camera Pose Estimation**<br>
  En et al. (2019). *ECCV Workshops* · [DOI](https://doi.org/10.1007/978-3-030-11009-3_46) · [Code](https://github.com/ensv/RPNet)

- **RelPose: Predicting Probabilistic Relative Rotation for Single Objects in the Wild**<br>
  Zhang et al. (2022). *ECCV* · [DOI](https://doi.org/10.1007/978-3-031-19821-2_34) · [Project](https://jasonyzhang.com/relpose/) · [Code](https://github.com/jasonyzhang/relpose)

- **RelPose++: Recovering 6D Poses from Sparse-View Observations**<br>
  Lin et al. (2024). *3DV* · [DOI](https://doi.org/10.1109/3dv62453.2024.00126) · [Project](https://amyxlase.github.io/relpose-plus-plus/) · [Code](https://github.com/amyxlase/relpose-plus-plus)

#### Scene coordinates and correspondence filtering

- **7-Scenes** · Scene Coordinate Regression Forests for Camera Relocalization in RGB-D Images<br>
  Shotton et al. (2013). *CVPR* · [DOI](https://doi.org/10.1109/cvpr.2013.377) · [Data](https://www.microsoft.com/en-us/research/project/rgb-d-dataset-7-scenes/)

- **DSAC\*** · Visual Camera Re-Localization from RGB and RGB-D Images Using DSAC<br>
  Brachmann & Rother (2021). *IEEE TPAMI* · [DOI](https://doi.org/10.1109/tpami.2021.3070754) · [Code](https://github.com/vislearn/dsacstar)

- **Accelerated Coordinate Encoding: Learning to Relocalize in Minutes Using RGB and Poses**<br>
  Brachmann et al. (2023). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52729.2023.00488) · [Project](https://nianticlabs.github.io/ace) · [Code](https://github.com/nianticlabs/ace)

- **OANet** · Learning Two-View Correspondences and Geometry Using Order-Aware Network<br>
  Zhang et al. (2019). *ICCV* · [DOI](https://doi.org/10.1109/iccv.2019.00594) · [Code](https://github.com/zjhthu/OANet)

- **CLNet** · Progressive Correspondence Pruning by Consensus Learning<br>
  Zhao et al. (2021). *ICCV* · [DOI](https://doi.org/10.1109/iccv48922.2021.00640) · [Code](https://github.com/sailor-z/CLNet)

### 3.3 Hybrid SfM and learned priors

- **PixSfM** · Pixel-Perfect Structure-from-Motion with Featuremetric Refinement<br>
  Lindenberger et al. (2021). *ICCV* · [DOI](https://doi.org/10.1109/iccv48922.2021.00593) · [Code](https://github.com/cvg/pixel-perfect-sfm)

- **MP-SfM: Monocular Surface Priors for Robust Structure-from-Motion**<br>
  Pataki et al. (2025). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52734.2025.02039) · [arXiv](https://arxiv.org/abs/2504.20040) · [Code](https://github.com/cvg/mpsfm)

- **Depth Anything: Unleashing the Power of Large-Scale Unlabeled Data**<br>
  Yang et al. (2024). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52733.2024.00987) · [Project](https://depth-anything.github.io) · [Code](https://github.com/LiheYoung/Depth-Anything)

- **Depth Anything V2**<br>
  Yang et al. (2024). *NeurIPS* · [DOI](https://doi.org/10.52202/079017-0688) · [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/26cfdcd8fe6fd75cc53e92963a656c58-Abstract-Conference.html) · [Project](https://depth-anything-v2.github.io) · [Code](https://github.com/DepthAnything/Depth-Anything-V2) · [DA-2K data](https://huggingface.co/datasets/depth-anything/DA-2K)

- **Depth Anything 3: Recovering the Visual Space from Any Views**<br>
  Lin et al. (2025). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.2511.10647) · [arXiv](https://arxiv.org/abs/2511.10647) · [Project](https://depth-anything-3.github.io/) · [Code](https://github.com/ByteDance-Seed/Depth-Anything-3) · [Weights](https://huggingface.co/depth-anything/DA3NESTED-GIANT-LARGE) · [Demo](https://huggingface.co/spaces/depth-anything/Depth-Anything-3)

- **Metric3D v2: A Versatile Monocular Geometric Foundation Model for Zero-Shot Metric Depth and Surface Normal Estimation**<br>
  Hu et al. (2024). *IEEE TPAMI* · [DOI](https://doi.org/10.1109/tpami.2024.3444912) · [Project](https://jugghm.github.io/Metric3Dv2/) · [Code](https://github.com/YvanYin/Metric3D) · [Demo](https://huggingface.co/spaces/JUGGHM/Metric3D)

[↑ Contents](#contents)

## 4. End-to-end and feed-forward SfM

### 4.1 End-to-end differentiable SfM

- **DeepSFM: Structure from Motion via Deep Bundle Adjustment**<br>
  Wei et al. (2020). *ECCV* · [DOI](https://doi.org/10.1007/978-3-030-58452-8_14) · [Project](https://weixk2015.github.io/DeepSFM/) · [Code](https://github.com/weixk2015/DeepSFM)

- **VGGSfM** · Visual Geometry Grounded Deep Structure from Motion<br>
  Wang et al. (2024). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52733.2024.02049) · [Project](https://vggsfm.github.io/) · [Code](https://github.com/facebookresearch/vggsfm) · [Models](https://huggingface.co/facebook/VGGSfM)

- **FlowMap: High-Quality Camera Poses, Intrinsics, and Depth via Gradient Descent**<br>
  Smith et al. (2025). *3DV* · [DOI](https://doi.org/10.1109/3dv66043.2025.00041) · [arXiv](https://arxiv.org/abs/2404.15259) · [Project](https://cameronosmith.github.io/flowmap/) · [Code](https://github.com/dcharatan/flowmap)

- **ACE0** · Scene Coordinate Reconstruction: Posing of Image Collections via Incremental Learning of a Relocalizer<br>
  Brachmann et al. (2024). *ECCV* · [DOI](https://doi.org/10.1007/978-3-031-72992-8_24) · [arXiv](https://arxiv.org/abs/2404.14351) · [Project](https://nianticlabs.github.io/acezero/) · [Code](https://github.com/nianticlabs/acezero)

- **PoseDiffusion: Solving Pose Estimation via Diffusion-Aided Bundle Adjustment**<br>
  Wang et al. (2023). *ICCV* · [DOI](https://doi.org/10.1109/iccv51070.2023.00896) · [Project](https://posediffusion.github.io/) · [Code](https://github.com/facebookresearch/PoseDiffusion)

- **Geometric deep SLAM** · Toward Geometric Deep SLAM<br>
  DeTone et al. (2017). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.1707.07410) · [arXiv](https://arxiv.org/abs/1707.07410)

### 4.2 Feed-forward pointmap regression

#### 4.2.1 The DUSt3R family

- <a name="dust3r"></a>**DUSt3R: Geometric 3D Vision Made Easy**<br>
  Wang et al. (2024). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52733.2024.01956) · [Code](https://github.com/naver/dust3r) · [Training data](https://github.com/naver/dust3r#datasets)

- <a name="mast3r"></a>**MASt3R** · Grounding Image Matching in 3D with MASt3R<br>
  Leroy et al. (2024). *ECCV* · [DOI](https://doi.org/10.1007/978-3-031-73220-1_5) · [Code](https://github.com/naver/mast3r) · [Demo](https://huggingface.co/spaces/naver/MASt3R)

- <a name="mast3r-sfm"></a>**MASt3R-SfM: A Fully-Integrated Solution for Unconstrained Structure-from-Motion**<br>
  Duisterhof et al. (2025). *3DV* · [DOI](https://doi.org/10.1109/3dv66043.2025.00008) · [arXiv](https://arxiv.org/abs/2409.19152) · [Code](https://github.com/naver/mast3r#mast3r-sfm)

- **Light3R-SfM: Towards Feed-Forward Structure-from-Motion**<br>
  Elflein et al. (2025). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52734.2025.01563) · [arXiv](https://arxiv.org/abs/2501.14914) · [Project](https://selflein.github.io/Light3R/)

- **Spann3R** · 3D Reconstruction with Spatial Memory<br>
  Wang & Agapito (2025a). *3DV* · [DOI](https://doi.org/10.1109/3dv66043.2025.00013) · [arXiv](https://arxiv.org/abs/2408.16061) · [Project](https://hengyiwang.github.io/projects/spanner) · [Code](https://github.com/HengyiWang/spann3r)

- **MUSt3R: Multi-View Network for Stereo 3D Reconstruction**<br>
  Cabon et al. (2025). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52734.2025.00106) · [arXiv](https://arxiv.org/abs/2503.01661) · [Code](https://github.com/naver/must3r)

- **CUT3R** · Continuous 3D Perception Model with Persistent State<br>
  Wang et al. (2025). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52734.2025.00983) · [arXiv](https://arxiv.org/abs/2501.12387) · [Project](https://cut3r.github.io/) · [Code](https://github.com/CUT3R/CUT3R)

- **Fast3R: Towards 3D Reconstruction of 1000+ Images in One Forward Pass**<br>
  Yang et al. (2025). *CVPR* · [DOI](https://doi.org/10.1109/CVPR52734.2025.02042) · [arXiv](https://arxiv.org/abs/2501.13928) · [Project](https://fast3r-3d.github.io/) · [Code](https://github.com/facebookresearch/fast3r) · [Weights](https://huggingface.co/jedyang97/Fast3R_ViT_Large_512/)

- **MV-DUSt3R+: Single-Stage Scene Reconstruction from Sparse Views in 2 Seconds**<br>
  Tang et al. (2025). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52734.2025.00498) · [arXiv](https://arxiv.org/abs/2412.06974) · [Project](https://mv-dust3rp.github.io/) · [Code](https://github.com/facebookresearch/mvdust3r)

- <a name="pow3r"></a>**Pow3R: Empowering Unconstrained 3D Reconstruction with Camera and Scene Priors**<br>
  Jang et al. (2025). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52734.2025.00108) · [arXiv](https://arxiv.org/abs/2503.17316) · [Code](https://github.com/naver/pow3r)

#### 4.2.2 The VGGT family and related models

- <a name="vggt"></a>**VGGT: Visual Geometry Grounded Transformer**<br>
  Wang et al. (2025). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.2503.11651) · [arXiv v1](https://arxiv.org/abs/2503.11651v1) · [Project](https://vgg-t.github.io/) · [Code](https://github.com/facebookresearch/vggt) · [Models](https://huggingface.co/facebook/VGGT-1B)

- **VGGT-Ω**<br>
  Wang et al. (2026). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.2605.15195) · [arXiv](https://arxiv.org/abs/2605.15195) · [Project](https://vggt-omega.github.io/) · [Code](https://github.com/facebookresearch/vggt-omega) · [Models](https://huggingface.co/facebook/VGGT-Omega) · [Demo](https://huggingface.co/spaces/facebook/vggt-omega)

- <a name="vgg-ttt"></a>**VGG-T³: Offline Feed-Forward 3D Reconstruction at Scale**<br>
  Elflein et al. (2026). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.2602.23361) · [arXiv v1](https://arxiv.org/abs/2602.23361v1) · [Project](https://research.nvidia.com/labs/dvl/projects/vgg-ttt/) · [Code](https://github.com/nv-dvl/vgg-ttt) · [Models](https://huggingface.co/nvidia/vgg-ttt)

- <a name="fastvggt"></a>**FastVGGT: Training-Free Acceleration of Visual Geometry Transformer**<br>
  Shen et al. (2025). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.2509.02560) · [arXiv](https://arxiv.org/abs/2509.02560) · [Project](https://mystorm16.github.io/fastvggt/) · [Code](https://github.com/mystorm16/FastVGGT)

- <a name="faster-vggt"></a>**Faster VGGT with Block-Sparse Global Attention**<br>
  Wang et al. (2025). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.2509.07120) · [arXiv v1](https://arxiv.org/abs/2509.07120v1) · [Project](https://brianwang00001.github.io/sparse-vggt/) · [Code](https://github.com/brianwang00001/sparse-vggt)

- <a name="vggt-long"></a>**VGGT-Long: Chunk It, Loop It, Align It – Pushing VGGT’s Limits on Kilometer-Scale Long RGB Sequences**<br>
  Deng et al. (2025). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.2507.16443) · [arXiv](https://arxiv.org/abs/2507.16443) · [Code](https://github.com/DengKaiCQ/VGGT-Long)

- **π³: Permutation-Equivariant Visual Geometry Learning**<br>
  Wang et al. (2026). *ICLR* · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/11a09e0aaa74867c6b0719c639fc09f8-Abstract-Conference.html) · [Project](https://yyfz.github.io/pi3/) · [Code](https://github.com/yyfz/Pi3)

- <a name="mapanything"></a>**MapAnything: Universal Feed-Forward Metric 3D Reconstruction**<br>
  Keetha et al. (2026). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.2509.13414) · [arXiv v3](https://arxiv.org/abs/2509.13414v3) · [Project](https://map-anything.github.io/) · [Code](https://github.com/facebookresearch/map-anything) · [Data preparation](https://github.com/facebookresearch/map-anything#data-processing-for-training--benchmarking) · [Demo](https://huggingface.co/spaces/facebook/map-anything)

- **AMB3R: Accurate Feed-Forward Metric-Scale 3D Reconstruction with Backend**<br>
  Wang & Agapito (2025b). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.2511.20343) · [arXiv](https://arxiv.org/abs/2511.20343) · [Project](https://hengyiwang.github.io/projects/amber) · [Code](https://github.com/HengyiWang/amb3r)

#### Dynamic scenes and SLAM

- **MonST3R: A Simple Approach for Estimating Geometry in the Presence of Motion**<br>
  Zhang et al. (2024). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.2410.03825) · [arXiv](https://arxiv.org/abs/2410.03825) · [Project](https://monst3r-project.github.io/) · [Code](https://github.com/Junyi42/monst3r)

- **MASt3R-SLAM: Real-Time Dense SLAM with 3D Reconstruction Priors**<br>
  Murai et al. (2025). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52734.2025.01556) · [arXiv](https://arxiv.org/abs/2412.12392) · [Project](https://edexheim.github.io/mast3r-slam/) · [Code](https://github.com/rmurai0610/MASt3R-SLAM)

- **SLAM3R: Real-Time Dense Scene Reconstruction from Monocular RGB Videos**<br>
  Liu et al. (2025). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52734.2025.01552) · [arXiv](https://arxiv.org/abs/2412.09401) · [Code](https://github.com/PKU-VCL-3DV/SLAM3R) · [I2P weights](https://huggingface.co/siyan824/slam3r_i2p) · [L2W weights](https://huggingface.co/siyan824/slam3r_l2w)

[↑ Contents](#contents)

## 5. Benchmarks and evaluation

### Photogrammetric and UAV benchmarks

- <a name="usegeo"></a>**UseGeo – A UAV-Based Multi-Sensor Dataset for Geospatial Research**<br>
  Nex et al. (2024). *ISPRS Open J. Photogramm. Remote Sens.* · [DOI](https://doi.org/10.1016/j.ophoto.2024.100070) · [Project](https://usegeo.fbk.eu/) · [Data](https://usegeo.fbk.eu/data) · [Data index](https://github.com/3DOM-FBK/UseGeo)

- <a name="isprs-multi-platform"></a>**ISPRS Multi-Platform** · ISPRS Benchmark for Multi-Platform Photogrammetry<br>
  Nex et al. (2015). *ISPRS Annals* · [DOI](https://doi.org/10.5194/isprsannals-ii-3-w4-135-2015) · [Project](https://www.isprs.org/resources/datasets/benchmarks/MultiPlatformPhoto/default.aspx) · [Orientation data](https://www.isprs.org/resources/datasets/benchmarks/MultiPlatformPhoto/download-data-io.aspx) · [Dense matching data](https://www.isprs.org/resources/datasets/benchmarks/MultiPlatformPhoto/download-data-dim.aspx)

- **ISPRS/EuroSDR** · Benchmarking High Density Image Matching for Oblique Airborne Imagery<br>
  Cavegn et al. (2014). *ISPRS Archives* · [DOI](https://doi.org/10.5194/isprsarchives-XL-3-45-2014) · [Project](https://ifpwww.ifp.uni-stuttgart.de/ISPRS-EuroSDR/ImageMatching/default.aspx)

- **ISPRS Vaihingen** · The ISPRS Benchmark on Urban Object Classification and 3D Building Reconstruction<br>
  Rottensteiner et al. (2012). *ISPRS Annals* · [DOI](https://doi.org/10.5194/isprsannals-I-3-293-2012) · [Project](https://www.isprs.org/resources/datasets/benchmarks/UrbanSemLab/default.aspx) · [Data](https://www.isprs.org/resources/datasets/benchmarks/UrbanSemLab/detection-and-reconstruction.aspx)

- **Dublin aerial survey (raw)** · 2015 Aerial Laser and Photogrammetry Survey of Dublin City Collection Record<br>
  Laefer et al. (2017). *New York University* · [DOI](https://doi.org/10.17609/N8MQ0N) · [Raw survey data](https://ultraviolet.library.nyu.edu/records/aqjnq-6c976)

- **DublinCity: Annotated LiDAR Point Cloud and Its Applications**<br>
  Zolanvari et al. (2019). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.1909.03613) · [arXiv](https://arxiv.org/abs/1909.03613) · [Annotation guide (archived)](https://web.archive.org/web/20260512095307/https://v-sense.scss.tcd.ie/dublincity/)

- **GauU-Scene: A Scene Reconstruction Benchmark on Large Scale 3D Reconstruction Dataset Using Gaussian Splatting**<br>
  Xiong et al. (2024). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.2401.14032) · [arXiv](https://arxiv.org/abs/2401.14032) · [Data access](https://saliteta.github.io/CUHKSZ_SMBU/) · [Alignment code](https://github.com/saliteta/lidar_SfM_alignment)

- **UAVScenes: A Multi-Modal Dataset for UAVs**<br>
  Wang et al. (2025). *ICCV* · [DOI](https://doi.org/10.1109/iccv51701.2025.02688) · [arXiv](https://arxiv.org/abs/2507.22412) · [Code](https://github.com/sijieaaa/UAVScenes) · [Data subset](https://huggingface.co/datasets/sijieaaa/UAVScenes) · [Download options](https://github.com/sijieaaa/UAVScenes#download)

### Computer vision benchmarks

- **CO3D / CO3Dv2** · Common Objects in 3D: Large-Scale Learning and Evaluation of Real-Life 3D Category Reconstruction<br>
  Reizenstein et al. (2021). *ICCV* · [DOI](https://doi.org/10.1109/iccv48922.2021.01072) · [Tools](https://github.com/facebookresearch/co3d) · [Data](https://github.com/facebookresearch/co3d#download-the-dataset)

- **ScanNet: Richly-Annotated 3D Reconstructions of Indoor Scenes**<br>
  Dai et al. (2017). *CVPR* · [DOI](https://doi.org/10.1109/cvpr.2017.261) · [Code](https://github.com/ScanNet/ScanNet) · [Data](http://www.scan-net.org/)

- **ScanNet++: A High-Fidelity Dataset of 3D Indoor Scenes**<br>
  Yeshwanth et al. (2023). *ICCV* · [DOI](https://doi.org/10.1109/iccv51070.2023.00008) · [Code](https://github.com/scannetpp/scannetpp) · [Data](https://kaldir.vc.in.tum.de/scannetpp/)

- **MegaDepth: Learning Single-View Depth Prediction from Internet Photos**<br>
  Li & Snavely (2018). *CVPR* · [DOI](https://doi.org/10.1109/cvpr.2018.00218) · [Code](https://github.com/zhengqili/MegaDepth) · [Data](https://www.cs.cornell.edu/projects/megadepth/)

- **ETH3D** · A Multi-View Stereo Benchmark with High-Resolution Images and Multi-Camera Videos<br>
  Schöps et al. (2017). *CVPR* · [DOI](https://doi.org/10.1109/cvpr.2017.272) · [Data](https://www.eth3d.net/datasets)

- **IMC Phototourism** · Image Matching across Wide Baselines: From Paper to Practice<br>
  Jin et al. (2021). *IJCV* · [DOI](https://doi.org/10.1007/s11263-020-01385-0) · [Code](https://github.com/ubc-vision/image-matching-benchmark) · [IMC data](https://www.cs.ubc.ca/research/image-matching-challenge/current/data/)

- **Tanks and Temples: Benchmarking Large-Scale Scene Reconstruction**<br>
  Knapitsch et al. (2017). *ACM TOG* · [DOI](https://doi.org/10.1145/3072959.3073599) · [Code](https://github.com/isl-org/TanksAndTemples) · [Data](https://www.tanksandtemples.org/download/)

- **DTU** · Large Scale Multi-View Stereopsis Evaluation<br>
  Jensen et al. (2014). *CVPR* · [DOI](https://doi.org/10.1109/cvpr.2014.59) · [Data](https://roboimagedata.compute.dtu.dk/)

- **DTU** · Large-Scale Data for Multiple-View Stereopsis<br>
  Aanæs et al. (2016). *IJCV* · [DOI](https://doi.org/10.1007/s11263-016-0902-9) · [Data](https://roboimagedata.compute.dtu.dk/)

- **Map-Free Visual Relocalization: Metric Pose Relative to a Single Image**<br>
  Arnold et al. (2022). *ECCV* · [DOI](https://doi.org/10.1007/978-3-031-19769-7_40) · [Project](https://nianticspatial.com/research/map-free) · [Code](https://github.com/nianticlabs/map-free-reloc) · [Data](https://nianticspatial.com/research/map-free/dataset)

### Additional datasets for reconstruction and view synthesis

- **Sintel** · A Naturalistic Open Source Movie for Optical Flow Evaluation<br>
  Butler et al. (2012). *ECCV* · [DOI](https://doi.org/10.1007/978-3-642-33783-3_44) · [Data](https://sintel.is.tue.mpg.de/)

- **RealEstate10K** · Stereo Magnification: Learning View Synthesis Using Multiplane Images<br>
  Zhou et al. (2018). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.1805.09817) · [arXiv](https://arxiv.org/abs/1805.09817) · [Project](https://people.eecs.berkeley.edu/~tinghuiz/projects/mpi/) · [Code](https://github.com/google/stereo-magnification) · [Data](https://google.github.io/realestate10k/download.html)

- **AerialMegaDepth: Learning Aerial-Ground Reconstruction and View Synthesis**<br>
  Vuong et al. (2025). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52734.2025.02019) · [arXiv](https://arxiv.org/abs/2504.13157) · [Project](https://aerial-megadepth.github.io/) · [Code](https://github.com/kvuong2711/aerial-megadepth) · [Data](https://huggingface.co/datasets/kvuong2711/aerialmegadepth)

- **Olbedo: An Albedo and Shading Aerial Dataset for Large-Scale Outdoor Environments**<br>
  Song et al. (2026). *CVPR* · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Song_Olbedo_An_Albedo_and_Shading_Aerial_Dataset_for_Large-Scale_Outdoor_CVPR_2026_paper.html) · [arXiv](https://arxiv.org/abs/2602.22025) · [Project](https://gdaosu.github.io/olbedo/) · [Code](https://github.com/GDAOSU/Olbedo) · [Data](https://huggingface.co/datasets/GDAOSU/Olbedo) · [Models](https://huggingface.co/GDAOSU/Olbedo) · [Demo](https://huggingface.co/spaces/GDAOSU/olbedo)

### Accuracy assessment and aerial reconstruction

- **ASPRS Positional Accuracy Standards for Digital Geospatial Data, Edition 2, Version 2**<br>
  ASPRS (2024). *ASPRS* · [DOI](https://doi.org/10.14358/ASPRS.PAS.2024)

- <a name="aerial-block-evaluation"></a>**An Evaluation of DUSt3R/MASt3R/VGGT 3D Reconstruction on Photogrammetric Aerial Blocks**<br>
  Wu et al. (2025). *Geo-spatial Information Science* · [DOI](https://doi.org/10.1080/10095020.2025.2597491) · [Data](https://usegeo.fbk.eu/data)

- **Surveys on Feed-Forward 3R Methods for High-Resolution Photogrammetric Images via Image Divide-and-Conquer Strategy**<br>
  Shen et al. (2025). *ISPRS Archives* · [DOI](https://doi.org/10.5194/isprs-archives-XLVIII-1-W5-2025-109-2025)

- **Assessing the Reconstruction Potential of 3D Vision Foundation Models for Oblique Photogrammetry**<br>
  Wang et al. (2026). *ISPRS Annals* · [DOI](https://doi.org/10.5194/isprs-annals-XI-2-2026-821-2026)

- **Multi-Sensor Verification of Rapid UAV Bridge Reconstruction: Onboard RTK and Laser Ranging Expose a Depth-Scale Bias Hidden by Image Consistency**<br>
  Chen et al. (2026). *Sensors* · [DOI](https://doi.org/10.3390/s26237558) · [Code and results](https://github.com/AYYCIAL/bridgerecon) · [Image access by permission](https://github.com/AYYCIAL/bridgerecon#data-availability)

[↑ Contents](#contents)

## 6. Photogrammetric practice

### Feature matching across viewpoints

- **Analysis of LightGlue Matching for Robust TIN-Based UAV Image Mosaicking**<br>
  Kim et al. (2025). *Remote Sensing* · [DOI](https://doi.org/10.3390/rs17223767)

- **To Glue or Not to Glue? Classical vs Learned Image Matching for Mobile Mapping Cameras to Textured Semantic 3D Building Models**<br>
  Gaisbauer et al. (2025). *ISPRS Annals* · [DOI](https://doi.org/10.5194/isprs-annals-x-1-w2-2025-35-2025) · [Code](https://github.com/simBauer/To_Glue_or_not_to_Glue)

- **Aerial-Ground Image Feature Matching via 3D Gaussian Splatting-Based Intermediate View Rendering**<br>
  Yu et al. (2026). *Geo-spatial Information Science* · [DOI](https://doi.org/10.1080/10095020.2026.2658226) · [Datasets](https://github.com/saedrna/RenderMatch#dataset)

### Applications and sensor integration

- <a name="inertial-token"></a>**Real-Time Visual–Inertial Indoor 3D Reconstruction with Inertial Token Injection and Topology-Guided Elastic Correction for Artifact Suppression**<br>
  Zhao et al. (2026). *Geo-spatial Information Science* · [DOI](https://doi.org/10.1080/10095020.2026.2740400)

- <a name="mast3r-fusion"></a>**MASt3R-Fusion: Integrating Feed-Forward Visual Model with IMU, GNSS for High-Functionality SLAM**<br>
  Zhou et al. (2026). *ISPRS J. Photogramm. Remote Sens.* · [DOI](https://doi.org/10.1016/j.isprsjprs.2026.06.022) · [Code](https://github.com/GREAT-WHU/MASt3R-Fusion) · [Wuhan data](https://github.com/GREAT-WHU/MASt3R-Fusion#run-on-wuhan-dataset-v--i--g)

- **TSC-Net: A Roadside Tree Structure Parameter Computation Network Using Street-View Images**<br>
  Long et al. (2026). *Geo-spatial Information Science* · [DOI](https://doi.org/10.1080/10095020.2026.2626665) · [Code](https://github.com/WHU-USI3DV/TSC-Net) · [Test data](https://github.com/WHU-USI3DV/TSC-Net#-datasets)

### Reconstruction and downstream applications

#### Neural radiance fields and Gaussian splatting

- **NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis**<br>
  Mildenhall et al. (2021). *Communications of the ACM* · [DOI](https://doi.org/10.1145/3503250) · [Project](https://www.matthewtancik.com/nerf)

- **Multi-Tiling Neural Radiance Field (NeRF)—Geometric Assessment on Large-Scale Aerial Datasets**<br>
  Xu et al. (2024). *The Photogrammetric Record* · [DOI](https://doi.org/10.1111/phor.12498) · [arXiv](https://arxiv.org/abs/2310.00530) · [Code](https://github.com/GDAOSU/multicamera_nerf) · [Sample data](https://github.com/GDAOSU/multicamera_nerf#datasets) · [Video](https://www.youtube.com/watch?v=8z3xfjRdSs8)

- **3DGS** · 3D Gaussian Splatting for Real-Time Radiance Field Rendering<br>
  Kerbl et al. (2023). *ACM TOG* · [DOI](https://doi.org/10.1145/3592433) · [Project](https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/) · [Code](https://github.com/graphdeco-inria/gaussian-splatting)

- **CF-3DGS** · COLMAP-Free 3D Gaussian Splatting<br>
  Fu et al. (2024). *CVPR* · [DOI](https://doi.org/10.1109/cvpr52733.2024.01965) · [Project](https://oasisyang.github.io/colmap-free-3dgs/) · [Code](https://github.com/NVlabs/CF-3DGS)

- **InstantSplat: Sparse-View Gaussian Splatting in Seconds**<br>
  Fan et al. (2025). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.2403.20309) · [arXiv v6](https://arxiv.org/abs/2403.20309v6) · [Project](https://instantsplat.github.io/) · [Code](https://github.com/NVlabs/InstantSplat)

- **Dynamic Urban Scene Modeling with 3D Gaussian Splatting from UAV Full Motion Videos**<br>
  Huang et al. (2025). *ISPRS Archives* · [DOI](https://doi.org/10.5194/isprs-archives-XLVIII-G-2025-649-2025)

#### Geoscience, ecology and change detection

- **‘Structure-from-Motion’ Photogrammetry: A Low-Cost, Effective Tool for Geoscience Applications**<br>
  Westoby et al. (2012). *Geomorphology* · [DOI](https://doi.org/10.1016/j.geomorph.2012.08.021)

- **Coral Mortality in a Mass Bleaching Event Influenced by Proximity to Diseased Tissue and Reef Topography**<br>
  Nivison et al. (2026). *Coral Reefs* · [DOI](https://doi.org/10.1007/s00338-026-02928-6) · [Code and data](https://github.com/cln98332/Coral-mortality-in-a-mass-bleaching-event)

- **A Volumetric Change Detection Framework Using UAV Oblique Photogrammetry – A Case Study of Ultra-High-Resolution Monitoring of Progressive Building Collapse**<br>
  Xu et al. (2021). *International Journal of Digital Earth* · [DOI](https://doi.org/10.1080/17538947.2021.1966527) · [Lab page](https://github.com/GDAOSU/Publications/blob/main/Garage.md)

- **PlanetScope** · An Evaluation of PlanetScope Images for 3D Reconstruction and Change Detection – Experimental Validations with Case Studies<br>
  Huang et al. (2022). *GIScience & Remote Sensing* · [DOI](https://doi.org/10.1080/15481603.2022.2060595) · [Ohio State article](https://engineering.osu.edu/news/2022/05/using-satellite-data-help-direct-response-natural-disasters)

[↑ Contents](#contents)

## 7. Future research directions

One way to combine deep learning with classical SfM is to use learned predictions to initialize bundle adjustment, as in [MASt3R-SfM](#mast3r-sfm). How much this improves accuracy on well-conditioned aerial blocks remains an open question.

<a name="high-resolution-processing-and-uncertainty-quantification"></a>
<a name="high-resolution-bundle-adjustment"></a>

### High-resolution processing and scalability

Can feed-forward SfM handle 500–5,000 images at 20–50 megapixels each? [FastVGGT](#fastvggt) merges tokens and [Faster VGGT](#faster-vggt) uses sparse attention. [VGG-T³](#vgg-ttt) and [VGGT-Long](#vggt-long) address large image counts. Both fine detail and consistent geometry across the entire block matter for mapping.

- **Real-Time Bundle Adjustment for Ultra-High-Resolution UAV Imagery Using Adaptive Patch-Based Feature Tracking**<br>
  Iz et al. (2025). *arXiv* · [DOI](https://doi.org/10.48550/arXiv.2511.06152) · [arXiv](https://arxiv.org/abs/2511.06152)

### Camera calibration and distortion modeling

[MapAnything](#mapanything) and [Pow3R](#pow3r) can use known camera intrinsics. Self-calibration would require estimating the intrinsics and lens distortion from the image block itself.

### Georeferencing and navigation sensor integration

[MASt3R-Fusion](#mast3r-fusion) combines visual predictions with GNSS and inertial observations. [Zhao et al.](#inertial-token) encode inertial measurements in a transformer. For aerial mapping, one option is to refine predicted poses by [bundle adjustment](#bundle-adjustment-and-optimization) with weighted ground control and navigation observations.

### Uncertainty quantification

How well do the confidence scores of [DUSt3R](#dust3r) and [MASt3R](#mast3r) predict metric error? A network trained to predict positional and pose uncertainty could be evaluated against independent measurements and compared with classical error propagation.

- **A Critical Analysis of Internal Reliability for Uncertainty Quantification of Dense Image Matching in Multi-View Stereo**<br>
  Huang & Qin (2023). *ISPRS Annals* · [DOI](https://doi.org/10.5194/isprs-annals-X-1-W1-2023-517-2023)

- **Uncertainty Estimation for Photogrammetric Point Clouds of UAV Imagery**<br>
  Huang & Qin (2025). *ISPRS Archives* · [DOI](https://doi.org/10.5194/isprs-archives-xlviii-g-2025-657-2025)

- **Error propagation** · Uncertainty Quantification Framework for Aerial and UAV Photogrammetry through Error Propagation<br>
  Huang & Qin (2026b). *ISPRS J. Photogramm. Remote Sens.* · [DOI](https://doi.org/10.1016/j.isprsjprs.2026.04.047) · [Python code](https://github.com/GDAOSU/UncertaintyQuantification) · [UseGeo data](https://usegeo.fbk.eu/data) · [Examples](https://github.com/GDAOSU/UncertaintyQuantification#-examples) · [Dortmund data](https://github.com/3DOM-FBK/NeRFBK)

### Training data diversity

Can training on aerial imagery with known camera positions and flight altitudes improve metric scale recovery? [UseGeo](#usegeo) and [ISPRS Multi-Platform](#isprs-multi-platform) offer aerial imagery for such studies. Training and evaluation must use separate sites and image blocks.

<a name="evaluation-across-flight-altitudes"></a>

### Evaluation infrastructure

Compare feed-forward and classical SfM on the same [aerial blocks](#aerial-block-evaluation) at full and reduced resolution. Report both angular pose accuracy and RMSE at independently surveyed check points. Sky2Ground covers a range of altitudes, but its evaluation does not include georeferenced check-point RMSE.

- **Sky2Ground: A Benchmark for Site Modeling under Varying Altitude**<br>
  Wang et al. (2026). *CVPR* · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Sky2Ground_A_Benchmark_for_Site_Modeling_under_Varying_Altitude_CVPR_2026_paper.html) · [Project](https://sky2ground2026.github.io/sky2ground/) · [Code](https://github.com/zhyw86/Sky2Ground) · [Data](https://huggingface.co/datasets/letsGoBlind/Sky2Ground)

[↑ Contents](#contents)

## Contributing

We welcome paper suggestions from the SfM community, including your own work. [Suggest a paper](https://github.com/GDAOSU/awesome-sfm/issues/new?template=paper.yml) with a DOI or preprint link and a sentence about its contribution. If you have a project page, code or data, please include those links too.

We review suggestions for future updates to this list. You can also [report a broken link or a citation error](https://github.com/GDAOSU/awesome-sfm/issues/new?template=correction.yml).

## License

This list is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The linked papers, datasets and software retain their respective licenses.
