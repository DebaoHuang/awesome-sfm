<h1 align="center">Awesome SfM Review</h1>

<p align="center">
  <strong>Structure-from-Motion from Classical Geometry to Feed-Forward Reconstruction:<br>A Review from the Photogrammetric Perspective</strong>
</p>

<p align="center">
  <a href="https://debaohuang.com/">Debao Huang</a> and <a href="https://u.osu.edu/qin.324/">Rongjun Qin</a><br>
  <em>Geo-spatial Information Science</em> (in press) &nbsp;·&nbsp; <a href="https://doi.org/10.1080/10095020.2026.2782226">10.1080/10095020.2026.2782226</a>
</p>

<a name="citation"></a>
<p align="center">
  <strong>Cite this review</strong> &nbsp;·&nbsp; <a href="citation/sfm-review.bib?raw=1">BibTeX</a> &nbsp;·&nbsp; <a href="citation/sfm-review.ris?raw=1">RIS (EndNote and Zotero)</a>
</p>

<details>
<summary>Copy the BibTeX entry</summary>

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

![Figure 1. Annual publication counts and milestones in structure from motion from 1977 to March 2026.](assets/figure-1-sfm-history.png)

*Figure 1. SfM publications and milestones. The Web of Science topic search for “structure-from-motion” includes applications and methods. The 2026 count covers January through March only.*

## Contents

The 228 references are grouped by section of the review.

| Section | Topics and resources |
| :--- | :--- |
| [1. Foundations and surveys](#1-foundations-and-surveys) | [Geometry](#origins-and-geometric-foundations) · [Large-scale reconstruction](#large-scale-reconstruction) · [Surveys](#sfm-slam-and-reconstruction-surveys) |
| [2. Classical SfM](#2-classical-sfm) | [Matching](#21-feature-detection-and-matching) · [Calibration](#22-camera-calibration) · [Bundle adjustment](#bundle-adjustment-and-optimization) · [Software](#open-source-pipelines) · [Georeferencing](#24-georeferencing) |
| [3. Learning in classical SfM](#3-learning-in-classical-sfm) | [Features](#31-learned-feature-detection-and-matching) · [Pose estimation](#32-pose-estimation) · [Hybrid methods](#33-hybrid-sfm-and-learned-priors) |
| [4. End-to-end and feed-forward SfM](#4-end-to-end-and-feed-forward-sfm) | [Differentiable SfM](#41-end-to-end-differentiable-sfm) · [DUSt3R](#421-the-dust3r-family) · [VGGT](#422-the-vggt-family-and-related-models) · [SLAM](#dynamic-scenes-and-slam) |
| [5. Benchmarks and evaluation](#5-benchmarks-and-evaluation) | [Aerial and UAV datasets](#photogrammetric-and-uav-benchmarks) · [Computer vision datasets](#computer-vision-benchmarks) · [Accuracy](#accuracy-assessment-and-aerial-reconstruction) |
| [6. Photogrammetric practice](#6-photogrammetric-practice) | [Cross-view matching](#feature-matching-across-viewpoints) · [Sensor integration](#applications-and-sensor-integration) |
| [7. Future research directions](#7-future-research-directions) | [Uncertainty](#high-resolution-processing-and-uncertainty-quantification) · [Flight altitude](#evaluation-across-flight-altitudes) |

## 1. Foundations and surveys

### Origins and geometric foundations

- **The Kinetic Depth Effect** — Wallach & O’Connell (1953). *Journal of Experimental Psychology*. [DOI](https://doi.org/10.1037/h0056880)
- **The Interpretation of Visual Motion** — Ullman (1977). *MIT, PhD thesis*. [thesis](https://dspace.mit.edu/entities/publication/21e61f8c-f787-4e96-b17f-100b5ba3bfb5)
- **The Interpretation of Structure from Motion** — Ullman (1979). *Proceedings of the Royal Society B*. [DOI](https://doi.org/10.1098/rspb.1979.0006)
- **Structure from Motion: Origins and Originality** — Granshaw (2018). *The Photogrammetric Record*. [DOI](https://doi.org/10.1111/phor.12237)
- **A Computer Algorithm for Reconstructing a Scene from Two Projections** — Longuet-Higgins (1981). *Nature*. [DOI](https://doi.org/10.1038/293133a0)
- **Shape and Motion from Image Streams under Orthography: A Factorization Method** — Tomasi & Kanade (1992). *IJCV*. [DOI](https://doi.org/10.1007/bf00129684)
- **In Defense of the Eight-Point Algorithm** — Hartley (1997). *IEEE TPAMI*. [DOI](https://doi.org/10.1109/34.601246)
- **Multiple View Geometry in Computer Vision** — Hartley & Zisserman (2003). *Cambridge University Press*. [DOI](https://doi.org/10.1017/cbo9780511811685) · [project](https://www.robots.ox.ac.uk/~vgg/hzbook/index.html)
- **Bundle Adjustment—a Modern Synthesis** — Triggs et al. (2000). *Vision Algorithms*. [DOI](https://doi.org/10.1007/3-540-44480-7_21)

### Large-scale reconstruction

- **Photo Tourism: Exploring Photo Collections in 3D** — Snavely et al. (2006). *SIGGRAPH*. [DOI](https://doi.org/10.1145/1179352.1141964) · [project](https://phototour.cs.washington.edu/) · [data](https://phototour.cs.washington.edu/datasets/)
- **Bundler** · Modeling the World from Internet Photo Collections — Snavely et al. (2008). *IJCV*. [DOI](https://doi.org/10.1007/s11263-007-0107-3) · [project](https://www.cs.cornell.edu/~snavely/bundler/) · [code](https://github.com/snavely/bundler_sfm)
- **Building Rome in a Day** — Agarwal et al. (2011). *Communications of the ACM*. [DOI](https://doi.org/10.1145/2001269.2001293) · [project](https://grail.cs.washington.edu/rome/)

### SfM, SLAM and reconstruction surveys

- **A Survey of Structure from Motion** — Özyeşil et al. (2017). *Acta Numerica*. [DOI](https://doi.org/10.1017/s096249291700006x)
- **A Taxonomy of Structure from Motion Methods** — Arrigoni (2025). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.2505.15814) · [arXiv](https://arxiv.org/abs/2505.15814)
- **Efficient Structure from Motion for Large-Scale UAV Images: A Review and a Comparison of SfM Tools** — Jiang et al. (2020). *ISPRS J. Photogramm. Remote Sens.* [DOI](https://doi.org/10.1016/j.isprsjprs.2020.04.016)
- **Structure from Motion Photogrammetry in Forestry: A Review** — Iglhaut et al. (2019). *Current Forestry Reports*. [DOI](https://doi.org/10.1007/s40725-019-00094-3)
- **Applications of Structure from Motion: A Survey** — Wei et al. (2013). *Journal of Zhejiang University SCIENCE C*. [DOI](https://doi.org/10.1631/jzus.cide1302)
- **A Comprehensive Survey of Visual SLAM Algorithms** — Macario Barros et al. (2022). *Robotics*. [DOI](https://doi.org/10.3390/robotics11010024)
- **Visual SLAM Algorithms: A Survey from 2010 to 2016** — Taketomi et al. (2017). *IPSJ Transactions on Computer Vision and Applications*. [DOI](https://doi.org/10.1186/s41074-017-0027-2)
- **Past, Present, and Future of Simultaneous Localization and Mapping: Toward the Robust-Perception Age** — Cadena et al. (2016). *IEEE Transactions on Robotics*. [DOI](https://doi.org/10.1109/tro.2016.2624754)
- **Advances in Feed-Forward 3D Reconstruction and View Synthesis: A Survey** — Zhang et al. (2025). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.2507.14501) · [arXiv](https://arxiv.org/abs/2507.14501) · [project](https://fnzhan.com/projects/Feed-Forward-3D) · [reading list](https://github.com/Inception3D/awesome-Feedforward-3D-and-NVS)
- **Review of Feed-Forward 3D Reconstruction: From DUSt3R to VGGT** — Zhang et al. (2025). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.2507.08448) · [arXiv](https://arxiv.org/abs/2507.08448)

[↑ Contents](#contents)

## 2. Classical SfM

<details>
<summary>Figure 2. The classical SfM pipeline</summary>

![Incremental and global SfM, from feature extraction and matching to bundle adjustment and georeferencing.](assets/figure-2-classical-sfm.png)

</details>

### 2.1 Feature detection and matching

- **Harris** · A Combined Corner and Edge Detector — Harris & Stephens (1988). *Alvey Vision Conference*. [DOI](https://doi.org/10.5244/C.2.23)
- **SIFT** · Object Recognition from Local Scale-Invariant Features — Lowe (1999). *ICCV*. [DOI](https://doi.org/10.1109/iccv.1999.790410) · [project](https://www.cs.ubc.ca/~lowe/keypoints/)
- **SIFT** · Distinctive Image Features from Scale-Invariant Keypoints — Lowe (2004). *IJCV*. [DOI](https://doi.org/10.1023/b:visi.0000029664.99615.94) · [project](https://www.cs.ubc.ca/~lowe/keypoints/)
- **SURF: Speeded up Robust Features** — Bay et al. (2006). *ECCV*. [DOI](https://doi.org/10.1007/11744023_32) · [project](https://people.ee.ethz.ch/~surf/download_ac.html) · [code](https://github.com/herbertbay/SURF)
- **FAST** · Machine Learning for High-Speed Corner Detection — Rosten & Drummond (2006). *ECCV*. [DOI](https://doi.org/10.1007/11744023_34) · [project](https://www.edwardrosten.com/work/fast.html)
- **BRIEF: Binary Robust Independent Elementary Features** — Calonder et al. (2010). *ECCV*. [DOI](https://doi.org/10.1007/978-3-642-15561-1_56)
- **ORB: An Efficient Alternative to SIFT or SURF** — Rublee et al. (2011). *ICCV*. [DOI](https://doi.org/10.1109/iccv.2011.6126544)
- **BRISK: Binary Robust Invariant Scalable Keypoints** — Leutenegger et al. (2011). *ICCV*. [DOI](https://doi.org/10.1109/iccv.2011.6126542) · [code](https://github.com/ethz-mrl/brisk)
- **KAZE Features** — Alcantarilla et al. (2012). *ECCV*. [DOI](https://doi.org/10.1007/978-3-642-33783-3_16) · [code](https://github.com/pablofdezalc/kaze)
- **Fast Explicit Diffusion for Accelerated Features in Nonlinear Scale Spaces** — Alcantarilla et al. (2013). *BMVC*. [DOI](https://doi.org/10.5244/c.27.13) · [code](https://github.com/pablofdezalc/akaze)
- **A Performance Evaluation of Local Descriptors** — Mikolajczyk & Schmid (2005). *IEEE TPAMI*. [DOI](https://doi.org/10.1109/tpami.2005.188) · [data](https://www.robots.ox.ac.uk/~vgg/research/affine/index.html)

#### Lines and planes

- **LSD: A Fast Line Segment Detector with a False Detection Control** — Von Gioi et al. (2010). *IEEE TPAMI*. [DOI](https://doi.org/10.1109/tpami.2008.300) · [implementation](https://www.ipol.im/pub/art/2012/gjmr-lsd/)
- **Structure-from-Motion Using Lines: Representation, Triangulation, and Bundle Adjustment** — Bartoli & Sturm (2005). *CVIU*. [DOI](https://doi.org/10.1016/j.cviu.2005.06.001)
- **Line-Based Structure from Motion for Urban Environments** — Schindler et al. (2006). *3DPVT*. [DOI](https://doi.org/10.1109/3dpvt.2006.90)
- **Robust Plane-Based Structure from Motion** — Zhou et al. (2012). *CVPR*. [DOI](https://doi.org/10.1109/cvpr.2012.6247837)
- **Locally Planar Patch Features for Real-Time Structure from Motion** — Molton et al. (2004). *BMVC*. [DOI](https://doi.org/10.5244/c.18.90)
- **Motion and Structure from Motion in a Piecewise Planar Environment** — Faugeras & Lustman (1988). *IJPRAI*. [DOI](https://doi.org/10.1142/s0218001488000285)
- **Line mapping** · 3D Line Mapping Revisited — Liu et al. (2023). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52729.2023.02054) · [code](https://github.com/cvg/limap) · [docs](https://b1ueber2y.me/projects/LIMAP/docs/index.html)

#### Image pair selection and view graphs

- **Scalable Recognition with a Vocabulary Tree** — Nistér & Stewenius (2006). *CVPR*. [DOI](https://doi.org/10.1109/cvpr.2006.264)
- **Object Retrieval with Large Vocabularies and Fast Spatial Matching** — Philbin et al. (2007). *CVPR*. [DOI](https://doi.org/10.1109/cvpr.2007.383172)
- **NetVLAD: CNN Architecture for Weakly Supervised Place Recognition** — Arandjelović et al. (2016). *CVPR*. [DOI](https://doi.org/10.1109/cvpr.2016.572) · [project](https://www.di.ens.fr/willow/research/netvlad/) · [code](https://github.com/Relja/netvlad)
- **GraphMatch: Efficient Large-Scale Graph Construction for Structure from Motion** — Cui et al. (2017). *3DV*. [DOI](https://doi.org/10.1109/3dv.2017.00028)
- **View-Graph Selection Framework for SfM** — Shah et al. (2018). *ECCV*. [DOI](https://doi.org/10.1007/978-3-030-01228-1_33)
- **Efficient SfM for Large-Scale UAV Images Based on Graph-Indexed BoW and Parallel-Constructed BA Optimization** — Liu et al. (2022). *Remote Sensing*. [DOI](https://doi.org/10.3390/rs14215619)
- **Graph-Based Consistent Matching for Structure-from-Motion** — Shen et al. (2016). *ECCV*. [DOI](https://doi.org/10.1007/978-3-319-46487-9_9)

### 2.2 Camera calibration

- **Decentred Lens-Systems** — Conrady (1919). *Monthly Notices of the Royal Astronomical Society*. [DOI](https://doi.org/10.1093/mnras/79.5.384)
- **Decentering Distortion of Lenses** — Brown (1966). *Photogrammetric Engineering*. [record](https://ndlsearch.ndl.go.jp/books/R100000136-I1572543025370475904)
- **Close-Range Camera Calibration** — Brown (1971). *Photogrammetric Engineering* 37 (8), 855–866. [record](https://ndlsearch.ndl.go.jp/books/R100000136-I1570009749197360000)
- **Analytical Self-Calibration** — Kenefick, Gyer & Harp (1972). *Photogrammetric Engineering* 38 (11), 1117–1126. [archived PDF](https://web.archive.org/web/20240418013432/https://www.asprs.org/wp-content/uploads/pers/1972journal/nov/1972_nov_1117-1126.pdf)
- **Digital Camera Self-Calibration** — Fraser (1997). *ISPRS J. Photogramm. Remote Sens.* [DOI](https://doi.org/10.1016/s0924-2716(97)00005-1)
- **A Flexible New Technique for Camera Calibration** — Zhang (2000). *IEEE TPAMI*. [DOI](https://doi.org/10.1109/34.888718) · [project](https://www.microsoft.com/en-us/research/project/a-flexible-new-technique-for-camera-calibration-2/)

### 2.3 SfM reconstruction

#### Relative orientation, minimal solvers and initialization

- **A Rational Algebraic Formulation of the Problem of Relative Orientation** — Thompson (1959). *The Photogrammetric Record*. [DOI](https://doi.org/10.1111/j.1477-9730.1959.tb01267.x)
- **An Efficient Solution to the Five-Point Relative Pose Problem** — Nistér (2004). *IEEE TPAMI*. [DOI](https://doi.org/10.1109/tpami.2004.17)
- **RANSAC** · Random Sample Consensus: A Paradigm for Model Fitting with Applications to Image Analysis and Automated Cartography — Fischler & Bolles (1981). *Communications of the ACM*. [DOI](https://doi.org/10.1145/358669.358692)
- **Complete Solution Classification for the Perspective-Three-Point Problem** — Gao et al. (2003). *IEEE TPAMI*. [DOI](https://doi.org/10.1109/tpami.2003.1217599)
- **An Analytic Solution for the Perspective 4-Point Problem** — Horaud et al. (1989). *Computer Vision, Graphics, and Image Processing*. [DOI](https://doi.org/10.1016/0734-189x(89)90052-2)
- **EPnP: An Accurate O(n) Solution to the PnP Problem** — Lepetit et al. (2009). *IJCV*. [DOI](https://doi.org/10.1007/s11263-008-0152-6) · [project](https://www.epfl.ch/labs/cvlab/software/multi-view-stereo/epnp/) · [code](https://github.com/cvlab-epfl/EPnP)
- **A Robust O (n) Solution to the Perspective-n-Point Problem** — Li et al. (2012). *IEEE TPAMI*. [DOI](https://doi.org/10.1109/tpami.2012.41)
- **Determining an Initial Image Pair for Fixing the Scale of a 3D Reconstruction from an Image Sequence** — Beder & Steffen (2006). *Pattern Recognition*. [DOI](https://doi.org/10.1007/11861898_66)
- **Camera triplets** · Revisiting Minimal Solver of Camera Triplets for Incremental Structure-from-Motion — Huang & Qin (2026a). *The Photogrammetric Record*. [DOI](https://doi.org/10.1111/phor.70041)

#### Incremental, global and hierarchical reconstruction

- **Towards Linear-Time Incremental Structure from Motion** — Wu (2013). *3DV*. [DOI](https://doi.org/10.1109/3dv.2013.25)
- **Scene Reconstruction and Visualization from Internet Photo Collections** — Snavely (2008). *University of Washington, PhD thesis*. [thesis](https://grail.cs.washington.edu/wp-content/uploads/2015/10/SnavelyPhd.pdf)
- **Efficient and Robust Large-Scale Rotation Averaging** — Chatterjee & Govindu (2013). *ICCV*. [DOI](https://doi.org/10.1109/iccv.2013.70)
- **Robust Rotation and Translation Estimation in Multiview Reconstruction** — Martinec & Pajdla (2007). *CVPR*. [DOI](https://doi.org/10.1109/cvpr.2007.383115)
- **Global Fusion of Relative Motions for Robust, Accurate and Scalable Structure from Motion** — Moulon et al. (2013). *ICCV*. [DOI](https://doi.org/10.1109/iccv.2013.403)
- **Robust Global Translations with 1DSfM** — Wilson & Snavely (2014). *ECCV*. [DOI](https://doi.org/10.1007/978-3-319-10578-9_5) · [project](https://www.cs.cornell.edu/projects/1dsfm/) · [code](https://github.com/wilsonkl/SfM_Init)
- **Combining Two-View Constraints for Motion Estimation** — Govindu (2001). *CVPR*. [DOI](https://doi.org/10.1109/cvpr.2001.990963)
- **Global Structure-from-Motion by Similarity Averaging** — Cui & Tan (2015). *ICCV*. [DOI](https://doi.org/10.1109/iccv.2015.105)
- **GLOMAP** · Global Structure-from-Motion Revisited — Pan et al. (2024). *ECCV*. [DOI](https://doi.org/10.1007/978-3-031-73661-2_4) · [arXiv](https://arxiv.org/abs/2407.20219) · [project](https://lpanaf.github.io/eccv24_glomap/) · [current code](https://github.com/colmap/colmap) · [original code](https://github.com/colmap/glomap) — Development continues in COLMAP.
- **Improving the Efficiency of Hierarchical Structure-and-Motion** — Gherardi et al. (2010). *CVPR*. [DOI](https://doi.org/10.1109/cvpr.2010.5539782)
- **Structure-and-Motion Pipeline on a Hierarchical Cluster Tree** — Farenzena et al. (2009). *ICCV Workshops*. [DOI](https://doi.org/10.1109/iccvw.2009.5457435)
- **Efficient Structure from Motion by Graph Optimization** — Havlena et al. (2010). *ECCV*. [DOI](https://doi.org/10.1007/978-3-642-15552-9_8)

#### Bundle adjustment and optimization

- **The Bundle Adjustment – Progress and Prospects** — Brown (1976). *XIII ISPRS Congress*. [paper](https://lear.inrialpes.fr/people/triggs/pubs/Brown-IAP76.pdf)
- **Observations and Least Squares** — Mikhail (1976). *IEP*. [record](https://books.google.com/books/about/Observations_and_Least_Squares.html?id=Yx3vAAAAMAAJ)
- **Close-Range Photogrammetry and 3D Imaging** — Luhmann et al. (2023). *De Gruyter*. [DOI](https://doi.org/10.1515/9783111029672)
- **A Method for the Solution of Certain Non-Linear Problems in Least Squares** — Levenberg (1944). *Quarterly of Applied Mathematics*. [DOI](https://doi.org/10.1090/qam/10666)
- **An Algorithm for Least-Squares Estimation of Nonlinear Parameters** — Marquardt (1963). *Journal of the Society for Industrial and Applied Mathematics*. [DOI](https://doi.org/10.1137/0111030)
- **A Testing Procedure for Use in Geodetic Networks** — Baarda (1968). *Netherlands Geodetic Commission*. [DOI](https://doi.org/10.54419/t8w4sg)
- **Multi-camera SfM** · Constrained Bundle Adjustment for Structure from Motion Using Uncalibrated Multi-Camera Systems — Huang et al. (2022). *ISPRS Annals*. [DOI](https://doi.org/10.5194/isprs-annals-V-2-2022-17-2022)
- **Motion constraints** · Bundle Adjustment with Motion Constraints for Uncalibrated Multi-Camera Systems at the Ground Level — Huang et al. (2024). *ISPRS J. Photogramm. Remote Sens.* [DOI](https://doi.org/10.1016/j.isprsjprs.2024.04.023) · [video](https://www.youtube.com/watch?v=PZBTL2nrwWs)
- **Ceres Solver** — Agarwal et al. (n.d.). *Software*. [site](https://ceres-solver.org/) · [code](https://github.com/ceres-solver/ceres-solver) · [docs](https://ceres-solver.github.io/ceres-solver/)
- **g2o: A General Framework for Graph Optimization** — Kümmerle et al. (2011). *ICRA*. [DOI](https://doi.org/10.1109/icra.2011.5979949) · [code](https://github.com/RainerKuemmerle/g2o)

#### Open-source pipelines

Table 2 compares these six pipelines. The OpenSfM entry links to both the current repository and the one cited in the paper.

- **Meshroom** · AliceVision Meshroom: An Open-Source 3D Reconstruction Pipeline — Griwodz et al. (2021). *ACM MMSys*. [DOI](https://doi.org/10.1145/3458305.3478443) · [project](https://meshroom.org/) · [code](https://github.com/alicevision/Meshroom)
- **COLMAP** · Structure-from-Motion Revisited — Schönberger & Frahm (2016). *CVPR*. [DOI](https://doi.org/10.1109/cvpr.2016.445) · [site](https://colmap.github.io/) · [code](https://github.com/colmap/colmap) · [data](https://colmap.github.io/datasets.html)
- **OpenMVG: Open Multiple View Geometry** — Moulon et al. (2017). *RRPR*. [DOI](https://doi.org/10.1007/978-3-319-56414-2_5) · [code](https://github.com/openMVG/openMVG) · [docs](https://openmvg.readthedocs.io/en/latest/)
- **ODM: A Command Line Toolkit to Generate Maps, Point Clouds, 3D Models and DEMs from Drone, Balloon or Kite Images** — OpenDroneMap contributors (n.d.). *Software*. [DOI](https://doi.org/10.5281/zenodo.3940598) · [project](https://opendronemap.org) · [code](https://github.com/OpenDroneMap/ODM) · [docs](https://docs.opendronemap.org/)
- **OpenSfM – An Open Source Structure from Motion Library** — Mapillary (n.d.). *Software*. [current code](https://github.com/OpenSfM/OpenSfM) · [cited repo](https://github.com/mapillary/OpenSfM) · [docs](https://opensfm.org/docs/)
- **MicMac – A Free, Open-Source Solution for Photogrammetry** — Rupnik et al. (2017). *Open Geospatial Data, Software and Standards*. [DOI](https://doi.org/10.1186/s40965-017-0027-2) · [code](https://github.com/micmacIGN/micmac) · [docs](https://github.com/micmacIGN/Documentation)

#### Photogrammetric software and manuals

- **Agisoft Metashape User Manual: Professional Edition** — Agisoft LLC (2019). *Agisoft*. [software](https://www.agisoft.com/)
- **Pix4D Photogrammetry Software** — Pix4D SA (n.d.). *Software*. [site](https://www.pix4d.com/)
- **DJI Terra** — DJI (n.d.). *Software*. [site](https://enterprise.dji.com/dji-terra)

#### Reconstruction and downstream applications

- **NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis** — Mildenhall et al. (2021). *Communications of the ACM*. [DOI](https://doi.org/10.1145/3503250) · [project](https://www.matthewtancik.com/nerf)
- **3DGS** · 3D Gaussian Splatting for Real-Time Radiance Field Rendering — Kerbl et al. (2023). *ACM TOG*. [DOI](https://doi.org/10.1145/3592433) · [project](https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/) · [code](https://github.com/graphdeco-inria/gaussian-splatting)
- **CF-3DGS** · COLMAP-Free 3D Gaussian Splatting — Fu et al. (2024). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52733.2024.01965) · [project](https://oasisyang.github.io/colmap-free-3dgs/) · [code](https://github.com/NVlabs/CF-3DGS)
- **InstantSplat: Sparse-View Gaussian Splatting in Seconds** — Fan et al. (2025). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.2403.20309) · [arXiv v6](https://arxiv.org/abs/2403.20309v6) · [project](https://instantsplat.github.io/) · [code](https://github.com/NVlabs/InstantSplat)
- **Dynamic Urban Scene Modeling with 3D Gaussian Splatting from UAV Full Motion Videos** — Huang et al. (2025). *ISPRS Archives*. [DOI](https://doi.org/10.5194/isprs-archives-XLVIII-G-2025-649-2025)
- **Multi-Tiling Neural Radiance Field (NeRF)—Geometric Assessment on Large-Scale Aerial Datasets** — Xu et al. (2024). *The Photogrammetric Record*. [DOI](https://doi.org/10.1111/phor.12498) · [arXiv](https://arxiv.org/abs/2310.00530) · [code](https://github.com/GDAOSU/multicamera_nerf) · [sample data](https://github.com/GDAOSU/multicamera_nerf#datasets) · [video](https://www.youtube.com/watch?v=8z3xfjRdSs8)
- **Coral Mortality in a Mass Bleaching Event Influenced by Proximity to Diseased Tissue and Reef Topography** — Nivison et al. (2026). *Coral Reefs*. [DOI](https://doi.org/10.1007/s00338-026-02928-6) · [code and data](https://github.com/cln98332/Coral-mortality-in-a-mass-bleaching-event)
- **A Volumetric Change Detection Framework Using UAV Oblique Photogrammetry – A Case Study of Ultra-High-Resolution Monitoring of Progressive Building Collapse** — Xu et al. (2021). *International Journal of Digital Earth*. [DOI](https://doi.org/10.1080/17538947.2021.1966527) · [lab page](https://github.com/GDAOSU/Publications/blob/main/Garage.md)

### 2.4 Georeferencing

- **‘Structure-from-Motion’ Photogrammetry: A Low-Cost, Effective Tool for Geoscience Applications** — Westoby et al. (2012). *Geomorphology*. [DOI](https://doi.org/10.1016/j.geomorph.2012.08.021)
- **UAV Photogrammetry** — Eisenbeiß (2009). *ETH Zurich, PhD thesis*. [DOI](https://doi.org/10.3929/ETHZ-A-005939264)
- **Unmanned Aerial Systems for Photogrammetry and Remote Sensing: A Review** — Colomina & Molina (2014). *ISPRS J. Photogramm. Remote Sens.* [DOI](https://doi.org/10.1016/j.isprsjprs.2014.02.013)
- **Optimising UAV Topographic Surveys Processed with Structure-from-Motion: Ground Control Quality, Quantity and Bundle Adjustment** — James et al. (2017). *Geomorphology*. [DOI](https://doi.org/10.1016/j.geomorph.2016.11.021)
- **Evaluating the Potential of Post-Processing Kinematic (PPK) Georeferencing for UAV-Based Structure-from-Motion (SfM) Photogrammetry and Surface Change Detection** — Zhang et al. (2019). *Earth Surface Dynamics*. [DOI](https://doi.org/10.5194/esurf-7-807-2019)
- **Accuracy Assessment of Real-Time Kinematics (RTK) Measurements on Unmanned Aerial Vehicles (UAV) for Direct Geo-Referencing** — Ekaso et al. (2020). *Geo-spatial Information Science*. [DOI](https://doi.org/10.1080/10095020.2019.1710437)
- **Optimization of Ground Control Point (GCP) Configuration for Unmanned Aerial Vehicle (UAV) Survey Using Structure from Motion (SfM)** — Villanueva & Blanco (2019). *ISPRS Archives*. [DOI](https://doi.org/10.5194/isprs-archives-xlii-4-w12-167-2019)
- **Influences of the Ground Control Point (GCP) Configuration on the UAV-Derived Structure from Motion (SfM) in the Coastal Environment** — Luppichini et al. (2025). *Earth Science Informatics*. [DOI](https://doi.org/10.1007/s12145-024-01677-w)
- **Enhancing Direct Georeferencing Using Real-Time Kinematic UAVs and Structure from Motion-Based Photogrammetry for Large-Scale Infrastructure** — Han & Han (2024). *Drones*. [DOI](https://doi.org/10.3390/drones8120736)
- **Accuracy Assessment of Post‐processing Kinematic Georeferencing Based on Uncrewed Aerial Vehicle‐based Structures from Motion Multi‐view Stereo Photogrammetry** — Hayamizu & Nakata (2024). *Geographical Research*. [DOI](https://doi.org/10.1111/1745-5871.12624)
- **UAV Photogrammetry Accuracy Assessment for Corridor Mapping Based on the Number and Distribution of Ground Control Points** — Ferrer-González et al. (2020). *Remote Sensing*. [DOI](https://doi.org/10.3390/rs12152447)
- **PlanetScope** · An Evaluation of PlanetScope Images for 3D Reconstruction and Change Detection – Experimental Validations with Case Studies — Huang et al. (2022). *GIScience & Remote Sensing*. [DOI](https://doi.org/10.1080/15481603.2022.2060595) · [Ohio State article](https://engineering.osu.edu/news/2022/05/using-satellite-data-help-direct-response-natural-disasters)

[↑ Contents](#contents)

## 3. Learning in classical SfM

<details>
<summary>Figure 3. Deep learning in SfM</summary>

![Three approaches to learning in SfM. Learned modules, differentiable pipelines and feed-forward reconstruction.](assets/figure-3-deep-learning.png)

</details>

### 3.1 Learned feature detection and matching

- **TILDE: A Temporally Invariant Learned Detector** — Verdie et al. (2015). *CVPR*. [DOI](https://doi.org/10.1109/cvpr.2015.7299165) · [project](https://www.epfl.ch/labs/cvlab/research/descriptors-and-keypoints/research-tilde/) · [code](https://github.com/vcg-uvic/TILDE)
- **Discriminative Learning of Deep Convolutional Feature Point Descriptors** — Simo-Serra et al. (2015). *ICCV*. [DOI](https://doi.org/10.1109/iccv.2015.22)
- **LIFT: Learned Invariant Feature Transform** — Yi et al. (2016). *ECCV*. [DOI](https://doi.org/10.1007/978-3-319-46466-4_28) · [code](https://github.com/cvlab-epfl/LIFT)
- **SuperPoint: Self-Supervised Interest Point Detection and Description** — DeTone et al. (2018). *CVPR Workshops*. [DOI](https://doi.org/10.1109/cvprw.2018.00060) · [code](https://github.com/magicleap/SuperPointPretrainedNetwork)
- **LF-Net: Learning Local Features from Images** — Ono et al. (2018). *NeurIPS*. [paper](https://papers.nips.cc/paper_files/paper/2018/hash/f5496252609c43eb8a3d147ab9b9c006-Abstract.html) · [code](https://github.com/vcg-uvic/lf-net-release)
- **D2-Net: A Trainable CNN for Joint Description and Detection of Local Features** — Dusmanu et al. (2019). *CVPR*. [DOI](https://doi.org/10.1109/cvpr.2019.00828) · [code](https://github.com/mihaidusmanu/d2-net)
- **R2D2: Reliable and Repeatable Detector and Descriptor** — Revaud et al. (2019). *NeurIPS*. [paper](https://papers.nips.cc/paper_files/paper/2019/hash/3198dfd0aef271d22f7bcddd6f12f5cb-Abstract.html) · [code](https://github.com/naver/r2d2)
- **ASLFeat: Learning Local Features of Accurate Shape and Localization** — Luo et al. (2020). *CVPR*. [DOI](https://doi.org/10.1109/cvpr42600.2020.00662) · [code](https://github.com/lzx551402/ASLFeat)
- **ALIKED: A Lighter Keypoint and Descriptor Extraction Network via Deformable Transformation** — Zhao et al. (2023). *IEEE TIM*. [DOI](https://doi.org/10.1109/tim.2023.3271000) · [code](https://github.com/Shiaoming/ALIKED)
- **DISK: Learning Local Features with Policy Gradient** — Tyszkiewicz et al. (2020). *NeurIPS*. [paper](https://papers.nips.cc/paper/2020/hash/a42a596fc71e17828440030074d15e74-Abstract.html) · [code](https://github.com/cvlab-epfl/disk)
- **XFeat: Accelerated Features for Lightweight Image Matching** — Potje et al. (2024). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52733.2024.00259) · [code](https://github.com/verlab/accelerated_features)
- **RDD: Robust Feature Detector and Descriptor Using Deformable Transformer** — Chen et al. (2025). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52734.2025.00599) · [arXiv](https://arxiv.org/abs/2505.08013) · [project](https://xtcpete.github.io/rdd/) · [code](https://github.com/xtcpete/rdd) · [training data](https://huggingface.co/datasets/xtcpete/air_ground)

#### Matching with sparse features

- **SuperGlue: Learning Feature Matching with Graph Neural Networks** — Sarlin et al. (2020). *CVPR*. [DOI](https://doi.org/10.1109/cvpr42600.2020.00499) · [project](https://psarlin.com/superglue) · [code](https://github.com/magicleap/SuperGluePretrainedNetwork)
- **LightGlue: Local Feature Matching at Light Speed** — Lindenberger et al. (2023). *ICCV*. [DOI](https://doi.org/10.1109/iccv51070.2023.01616) · [code](https://github.com/cvg/LightGlue) · [demo](https://huggingface.co/spaces/ETH-CVG/LightGlue)
- **OmniGlue: Generalizable Feature Matching with Foundation Model Guidance** — Jiang et al. (2024). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52733.2024.01878) · [project](https://hwjiang1510.github.io/OmniGlue) · [code](https://github.com/google-research/omniglue)

#### Dense and semi-dense matching

<details>
<summary>Figure 4. Multi-view consistency in detector-free matching</summary>

![Pairwise correspondences for the same point can fail to form a consistent feature track across images.](assets/figure-4-feature-tracks.png)

</details>

- **Neighbourhood Consensus Networks** — Rocco et al. (2018). *NeurIPS*. [paper](https://papers.nips.cc/paper_files/paper/2018/hash/8f7d807e1f53eff5f9efbe5cb81090fb-Abstract.html) · [project](https://www.di.ens.fr/willow/research/ncnet/) · [code](https://github.com/ignacio-rocco/ncnet)
- **Efficient Neighbourhood Consensus Networks via Submanifold Sparse Convolutions** — Rocco et al. (2020). *ECCV*. [DOI](https://doi.org/10.1007/978-3-030-58545-7_35) · [code](https://github.com/ignacio-rocco/sparse-ncnet)
- **DualRC-Net** · Dual-Resolution Correspondence Networks — Li et al. (2020). *NeurIPS*. [paper](https://papers.nips.cc/paper/2020/hash/c91591a8d461c2869b9f535ded3e213e-Abstract.html) · [project](https://dualrcnet.active.vision/) · [code](https://github.com/ActiveVisionLab/DualRC-Net)
- **LoFTR: Detector-Free Local Feature Matching with Transformers** — Sun et al. (2021). *CVPR*. [DOI](https://doi.org/10.1109/cvpr46437.2021.00881) · [project](https://zju3dv.github.io/loftr/) · [code](https://github.com/zju3dv/LoFTR)
- **QuadTree Attention for Vision Transformers** — Tang et al. (2022). *ICLR*. [paper](https://openreview.net/forum?id=fR-EnKWL_Zb) · [code](https://github.com/Tangshitao/QuadTreeAttention)
- **ASpanFormer: Detector-Free Image Matching with Adaptive Span Transformer** — Chen et al. (2022). *ECCV*. [DOI](https://doi.org/10.1007/978-3-031-19824-3_2) · [project](https://aspanformer.github.io/) · [code](https://github.com/apple-aiml-research/ml-aspanformer)
- **Efficient LoFTR: Semi-Dense Local Feature Matching with Sparse-like Speed** — Wang et al. (2024). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52733.2024.02047) · [project](https://zju3dv.github.io/efficientloftr) · [code](https://github.com/zju3dv/EfficientLoFTR)
- **RoMa: Robust Dense Feature Matching** — Edstedt et al. (2024). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52733.2024.01871) · [project](https://parskatt.github.io/RoMa/) · [code](https://github.com/Parskatt/RoMa)
- **Attention Is All You Need** — Vaswani et al. (2017). *NeurIPS*. [paper](https://papers.nips.cc/paper/2017/hash/3f5ee243547dee91fbd053c1c4a845aa-Abstract.html) · [Tensor2Tensor](https://github.com/tensorflow/tensor2tensor)

#### Reconstruction and visual disambiguation

- **Detector-Free SfM** · Detector-Free Structure from Motion — He et al. (2024). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52733.2024.02040) · [project](https://zju3dv.github.io/DetectorFreeSfM/) · [code](https://github.com/zju3dv/DetectorFreeSfM)
- **Doppelgangers: Learning to Disambiguate Images of Similar Structures** — Cai et al. (2023). *ICCV*. [DOI](https://doi.org/10.1109/iccv51070.2023.00010) · [project](https://doppelgangers-3d.github.io/) · [code](https://github.com/RuojinCai/doppelgangers)
- **Doppelgangers++: Improved Visual Disambiguation with Geometric 3D Features** — Xiangli et al. (2025). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52734.2025.02530) · [arXiv](https://arxiv.org/abs/2412.05826) · [project](https://doppelgangers25.github.io/doppelgangers_plusplus/) · [code](https://github.com/doppelgangers25/doppelgangers-plusplus)

### 3.2 Pose estimation

#### Absolute pose regression

- **PoseNet: A Convolutional Network for Real-Time 6-DOF Camera Relocalization** — Kendall et al. (2015). *ICCV*. [DOI](https://doi.org/10.1109/iccv.2015.336) · [arXiv](https://arxiv.org/abs/1505.07427) · [code](https://github.com/alexgkendall/caffe-posenet)
- **Modelling Uncertainty in Deep Learning for Camera Relocalization** — Kendall & Cipolla (2016). *ICRA*. [DOI](https://doi.org/10.1109/icra.2016.7487679) · [arXiv](https://arxiv.org/abs/1509.05909)
- **Image-Based Localization Using LSTMs for Structured Feature Correlation** — Walch et al. (2017). *ICCV*. [DOI](https://doi.org/10.1109/iccv.2017.75) · [arXiv](https://arxiv.org/abs/1611.07890) · [TUM LSI data](https://github.com/NavVisResearch/NavVis-Indoor-Dataset)
- **Geometry-Aware Learning of Maps for Camera Localization** — Brahmbhatt et al. (2018). *CVPR*. [DOI](https://doi.org/10.1109/cvpr.2018.00277) · [code](https://github.com/NVlabs/geomapnet)
- **Geometric Loss Functions for Camera Pose Regression with Deep Learning** — Kendall & Cipolla (2017). *CVPR*. [DOI](https://doi.org/10.1109/cvpr.2017.694) · [arXiv](https://arxiv.org/abs/1704.00390)
- **Understanding the Limitations of CNN-Based Absolute Camera Pose Regression** — Sattler et al. (2019). *CVPR*. [DOI](https://doi.org/10.1109/cvpr.2019.00342) · [code](https://github.com/tsattler/understanding_apr) · [data](https://github.com/tsattler/understanding_apr#datasets)

#### Relative pose regression

- **Relative Camera Pose Estimation Using Convolutional Neural Networks** — Melekhov et al. (2017). *ACIVS*. [DOI](https://doi.org/10.1007/978-3-319-70353-4_57)
- **RPNet: An End-to-End Network for Relative Camera Pose Estimation** — En et al. (2019). *ECCV Workshops*. [DOI](https://doi.org/10.1007/978-3-030-11009-3_46) · [code](https://github.com/ensv/RPNet)
- **RelPose: Predicting Probabilistic Relative Rotation for Single Objects in the Wild** — Zhang et al. (2022). *ECCV*. [DOI](https://doi.org/10.1007/978-3-031-19821-2_34) · [project](https://jasonyzhang.com/relpose/) · [code](https://github.com/jasonyzhang/relpose)
- **RelPose++: Recovering 6D Poses from Sparse-View Observations** — Lin et al. (2024). *3DV*. [DOI](https://doi.org/10.1109/3dv62453.2024.00126) · [project](https://amyxlase.github.io/relpose-plus-plus/) · [code](https://github.com/amyxlase/relpose-plus-plus)

#### Scene coordinates and correspondence filtering

- **7-Scenes** · Scene Coordinate Regression Forests for Camera Relocalization in RGB-D Images — Shotton et al. (2013). *CVPR*. [DOI](https://doi.org/10.1109/cvpr.2013.377) · [data](https://www.microsoft.com/en-us/research/project/rgb-d-dataset-7-scenes/)
- **DSAC*** · Visual Camera Re-Localization from RGB and RGB-D Images Using DSAC — Brachmann & Rother (2021). *IEEE TPAMI*. [DOI](https://doi.org/10.1109/tpami.2021.3070754) · [code](https://github.com/vislearn/dsacstar)
- **Accelerated Coordinate Encoding: Learning to Relocalize in Minutes Using RGB and Poses** — Brachmann et al. (2023). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52729.2023.00488) · [project](https://nianticlabs.github.io/ace) · [code](https://github.com/nianticlabs/ace)
- **OANet** · Learning Two-View Correspondences and Geometry Using Order-Aware Network — Zhang et al. (2019). *ICCV*. [DOI](https://doi.org/10.1109/iccv.2019.00594) · [code](https://github.com/zjhthu/OANet)
- **CLNet** · Progressive Correspondence Pruning by Consensus Learning — Zhao et al. (2021). *ICCV*. [DOI](https://doi.org/10.1109/iccv48922.2021.00640) · [code](https://github.com/sailor-z/CLNet)

### 3.3 Hybrid SfM and learned priors

- **PixSfM** · Pixel-Perfect Structure-from-Motion with Featuremetric Refinement — Lindenberger et al. (2021). *ICCV*. [DOI](https://doi.org/10.1109/iccv48922.2021.00593) · [code](https://github.com/cvg/pixel-perfect-sfm)
- **MP-SfM: Monocular Surface Priors for Robust Structure-from-Motion** — Pataki et al. (2025). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52734.2025.02039) · [arXiv](https://arxiv.org/abs/2504.20040) · [code](https://github.com/cvg/mpsfm)
- **Depth Anything: Unleashing the Power of Large-Scale Unlabeled Data** — Yang et al. (2024). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52733.2024.00987) · [project](https://depth-anything.github.io) · [code](https://github.com/LiheYoung/Depth-Anything)
- **Depth Anything V2** — Yang et al. (2024). *NeurIPS*. [DOI](https://doi.org/10.52202/079017-0688) · [paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/26cfdcd8fe6fd75cc53e92963a656c58-Abstract-Conference.html) · [project](https://depth-anything-v2.github.io) · [code](https://github.com/DepthAnything/Depth-Anything-V2) · [DA-2K data](https://huggingface.co/datasets/depth-anything/DA-2K)
- **Depth Anything 3: Recovering the Visual Space from Any Views** — Lin et al. (2025). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.2511.10647) · [arXiv](https://arxiv.org/abs/2511.10647) · [project](https://depth-anything-3.github.io/) · [code](https://github.com/ByteDance-Seed/Depth-Anything-3) · [weights](https://huggingface.co/depth-anything/DA3NESTED-GIANT-LARGE) · [demo](https://huggingface.co/spaces/depth-anything/Depth-Anything-3)
- **Metric3D v2: A Versatile Monocular Geometric Foundation Model for Zero-Shot Metric Depth and Surface Normal Estimation** — Hu et al. (2024). *IEEE TPAMI*. [DOI](https://doi.org/10.1109/tpami.2024.3444912) · [project](https://jugghm.github.io/Metric3Dv2/) · [code](https://github.com/YvanYin/Metric3D) · [demo](https://huggingface.co/spaces/JUGGHM/Metric3D)
- **DINOv2: Learning Robust Visual Features without Supervision** — Oquab et al. (2023). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.2304.07193) · [arXiv](https://arxiv.org/abs/2304.07193) · [project](https://dinov2.metademolab.com) · [code](https://github.com/facebookresearch/dinov2)

[↑ Contents](#contents)

## 4. End-to-end and feed-forward SfM

### 4.1 End-to-end differentiable SfM

- **DeepSFM: Structure from Motion via Deep Bundle Adjustment** — Wei et al. (2020). *ECCV*. [DOI](https://doi.org/10.1007/978-3-030-58452-8_14) · [project](https://weixk2015.github.io/DeepSFM/) · [code](https://github.com/weixk2015/DeepSFM)
- **VGGSfM** · Visual Geometry Grounded Deep Structure from Motion — Wang et al. (2024). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52733.2024.02049) · [project](https://vggsfm.github.io/) · [code](https://github.com/facebookresearch/vggsfm) · [models](https://huggingface.co/facebook/VGGSfM)
- **FlowMap: High-Quality Camera Poses, Intrinsics, and Depth via Gradient Descent** — Smith et al. (2025). *3DV*. [DOI](https://doi.org/10.1109/3dv66043.2025.00041) · [arXiv](https://arxiv.org/abs/2404.15259) · [project](https://cameronosmith.github.io/flowmap/) · [code](https://github.com/dcharatan/flowmap)
- **ACE0** · Scene Coordinate Reconstruction: Posing of Image Collections via Incremental Learning of a Relocalizer — Brachmann et al. (2024). *ECCV*. [DOI](https://doi.org/10.1007/978-3-031-72992-8_24) · [arXiv](https://arxiv.org/abs/2404.14351) · [project](https://nianticlabs.github.io/acezero/) · [code](https://github.com/nianticlabs/acezero)
- **PoseDiffusion: Solving Pose Estimation via Diffusion-Aided Bundle Adjustment** — Wang et al. (2023). *ICCV*. [DOI](https://doi.org/10.1109/iccv51070.2023.00896) · [project](https://posediffusion.github.io/) · [code](https://github.com/facebookresearch/PoseDiffusion)
- **Geometric deep SLAM** · Toward Geometric Deep SLAM — DeTone et al. (2017). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.1707.07410) · [arXiv](https://arxiv.org/abs/1707.07410)

### 4.2 Feed-forward pointmap regression

Table 3 compares feed-forward methods. The numerical comparisons use VGGT v1 and MapAnything v3.

#### 4.2.1 The DUSt3R family

- **DUSt3R: Geometric 3D Vision Made Easy** — Wang et al. (2024). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52733.2024.01956) · [code](https://github.com/naver/dust3r) · [training data](https://github.com/naver/dust3r#datasets)
- **MASt3R** · Grounding Image Matching in 3D with MASt3R — Leroy et al. (2024). *ECCV*. [DOI](https://doi.org/10.1007/978-3-031-73220-1_5) · [code](https://github.com/naver/mast3r) · [demo](https://huggingface.co/spaces/naver/MASt3R)
- **MASt3R-SfM: A Fully-Integrated Solution for Unconstrained Structure-from-Motion** — Duisterhof et al. (2025). *3DV*. [DOI](https://doi.org/10.1109/3dv66043.2025.00008) · [arXiv](https://arxiv.org/abs/2409.19152) · [code](https://github.com/naver/mast3r#mast3r-sfm)
- **Light3R-SfM: Towards Feed-Forward Structure-from-Motion** — Elflein et al. (2025). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52734.2025.01563) · [arXiv](https://arxiv.org/abs/2501.14914) · [project](https://selflein.github.io/Light3R/)
- **Spann3R** · 3D Reconstruction with Spatial Memory — Wang & Agapito (2025a). *3DV*. [DOI](https://doi.org/10.1109/3dv66043.2025.00013) · [arXiv](https://arxiv.org/abs/2408.16061) · [project](https://hengyiwang.github.io/projects/spanner) · [code](https://github.com/HengyiWang/spann3r)
- **MUSt3R: Multi-View Network for Stereo 3D Reconstruction** — Cabon et al. (2025). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52734.2025.00106) · [arXiv](https://arxiv.org/abs/2503.01661) · [code](https://github.com/naver/must3r)
- **CUT3R** · Continuous 3D Perception Model with Persistent State — Wang et al. (2025). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52734.2025.00983) · [arXiv](https://arxiv.org/abs/2501.12387) · [project](https://cut3r.github.io/) · [code](https://github.com/CUT3R/CUT3R)
- **Fast3R: Towards 3D Reconstruction of 1000+ Images in One Forward Pass** — Yang et al. (2025). *CVPR*. [DOI](https://doi.org/10.1109/CVPR52734.2025.02042) · [arXiv](https://arxiv.org/abs/2501.13928) · [project](https://fast3r-3d.github.io/) · [code](https://github.com/facebookresearch/fast3r) · [weights](https://huggingface.co/jedyang97/Fast3R_ViT_Large_512/)
- **Pow3R: Empowering Unconstrained 3D Reconstruction with Camera and Scene Priors** — Jang et al. (2025). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52734.2025.00108) · [arXiv](https://arxiv.org/abs/2503.17316) · [code](https://github.com/naver/pow3r)

#### 4.2.2 The VGGT family and related models

- **VGGT: Visual Geometry Grounded Transformer** — Wang et al. (2025). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.2503.11651) · [arXiv v1](https://arxiv.org/abs/2503.11651v1) · [project](https://vgg-t.github.io/) · [code](https://github.com/facebookresearch/vggt) · [models](https://huggingface.co/facebook/VGGT-1B)
- **VGGT-Ω** — Wang et al. (2026). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.2605.15195) · [arXiv](https://arxiv.org/abs/2605.15195) · [project](https://vggt-omega.github.io/) · [code](https://github.com/facebookresearch/vggt-omega) · [models](https://huggingface.co/facebook/VGGT-Omega) · [demo](https://huggingface.co/spaces/facebook/vggt-omega)
- **VGG-T3: Offline Feed-Forward 3D Reconstruction at Scale** — Elflein et al. (2026). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.2602.23361) · [arXiv v1](https://arxiv.org/abs/2602.23361v1) · [project](https://research.nvidia.com/labs/dvl/projects/vgg-ttt/) · [code](https://github.com/nv-dvl/vgg-ttt) · [models](https://huggingface.co/nvidia/vgg-ttt)
- **FastVGGT: Training-Free Acceleration of Visual Geometry Transformer** — Shen et al. (2025). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.2509.02560) · [arXiv](https://arxiv.org/abs/2509.02560) · [project](https://mystorm16.github.io/fastvggt/) · [code](https://github.com/mystorm16/FastVGGT)
- **Faster VGGT with Block-Sparse Global Attention** — Wang et al. (2025). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.2509.07120) · [arXiv v1](https://arxiv.org/abs/2509.07120v1) · [project](https://brianwang00001.github.io/sparse-vggt/) · [code](https://github.com/brianwang00001/sparse-vggt)
- **VGGT-Long: Chunk It, Loop It, Align It – Pushing VGGT’s Limits on Kilometer-Scale Long RGB Sequences** — Deng et al. (2025). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.2507.16443) · [arXiv](https://arxiv.org/abs/2507.16443) · [code](https://github.com/DengKaiCQ/VGGT-Long)
- **π³: Permutation-Equivariant Visual Geometry Learning** — Wang et al. (2026). *ICLR*. [paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/11a09e0aaa74867c6b0719c639fc09f8-Abstract-Conference.html) · [project](https://yyfz.github.io/pi3/) · [code](https://github.com/yyfz/Pi3)
- **MapAnything: Universal Feed-Forward Metric 3D Reconstruction** — Keetha et al. (2026). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.2509.13414) · [arXiv v3](https://arxiv.org/abs/2509.13414v3) · [project](https://map-anything.github.io/) · [code](https://github.com/facebookresearch/map-anything) · [data preparation](https://github.com/facebookresearch/map-anything#data-processing-for-training--benchmarking) · [demo](https://huggingface.co/spaces/facebook/map-anything)
- **AMB3R: Accurate Feed-Forward Metric-Scale 3D Reconstruction with Backend** — Wang & Agapito (2025b). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.2511.20343) · [arXiv](https://arxiv.org/abs/2511.20343) · [project](https://hengyiwang.github.io/projects/amber) · [code](https://github.com/HengyiWang/amb3r)

#### Dynamic scenes and SLAM

- **MonST3R: A Simple Approach for Estimating Geometry in the Presence of Motion** — Zhang et al. (2024). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.2410.03825) · [arXiv](https://arxiv.org/abs/2410.03825) · [project](https://monst3r-project.github.io/) · [code](https://github.com/Junyi42/monst3r)
- **MV-DUSt3R+: Single-Stage Scene Reconstruction from Sparse Views in 2 Seconds** — Tang et al. (2025). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52734.2025.00498) · [arXiv](https://arxiv.org/abs/2412.06974) · [project](https://mv-dust3rp.github.io/) · [code](https://github.com/facebookresearch/mvdust3r)
- **MASt3R-SLAM: Real-Time Dense SLAM with 3D Reconstruction Priors** — Murai et al. (2025). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52734.2025.01556) · [arXiv](https://arxiv.org/abs/2412.12392) · [project](https://edexheim.github.io/mast3r-slam/) · [code](https://github.com/rmurai0610/MASt3R-SLAM)
- **SLAM3R: Real-Time Dense Scene Reconstruction from Monocular RGB Videos** — Liu et al. (2025). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52734.2025.01552) · [arXiv](https://arxiv.org/abs/2412.09401) · [code](https://github.com/PKU-VCL-3DV/SLAM3R) · [I2P weights](https://huggingface.co/siyan824/slam3r_i2p) · [L2W weights](https://huggingface.co/siyan824/slam3r_l2w)

[↑ Contents](#contents)

## 5. Benchmarks and evaluation

### Photogrammetric and UAV benchmarks

Table 4 covers aerial and UAV datasets. The two Dublin entries describe the original survey and the annotated point cloud.

- **UseGeo – A UAV-Based Multi-Sensor Dataset for Geospatial Research** — Nex et al. (2024). *ISPRS Open J. Photogramm. Remote Sens.* [DOI](https://doi.org/10.1016/j.ophoto.2024.100070) · [project](https://usegeo.fbk.eu/) · [data](https://usegeo.fbk.eu/data) · [data index](https://github.com/3DOM-FBK/UseGeo)
- **ISPRS Multi-Platform** · ISPRS Benchmark for Multi-Platform Photogrammetry — Nex et al. (2015). *ISPRS Annals*. [DOI](https://doi.org/10.5194/isprsannals-ii-3-w4-135-2015) · [project](https://www.isprs.org/resources/datasets/benchmarks/MultiPlatformPhoto/default.aspx) · [orientation data](https://www.isprs.org/resources/datasets/benchmarks/MultiPlatformPhoto/download-data-io.aspx) · [dense matching data](https://www.isprs.org/resources/datasets/benchmarks/MultiPlatformPhoto/download-data-dim.aspx)
- **ISPRS/EuroSDR** · Benchmarking High Density Image Matching for Oblique Airborne Imagery — Cavegn et al. (2014). *ISPRS Archives*. [DOI](https://doi.org/10.5194/isprsarchives-XL-3-45-2014) · [project](https://ifpwww.ifp.uni-stuttgart.de/ISPRS-EuroSDR/ImageMatching/default.aspx)
- **ISPRS Vaihingen** · The ISPRS Benchmark on Urban Object Classification and 3D Building Reconstruction — Rottensteiner et al. (2012). *ISPRS Annals*. [DOI](https://doi.org/10.5194/isprsannals-I-3-293-2012) · [project](https://www.isprs.org/resources/datasets/benchmarks/UrbanSemLab/default.aspx) · [data](https://www.isprs.org/resources/datasets/benchmarks/UrbanSemLab/detection-and-reconstruction.aspx)
- **Dublin aerial survey** · 2015 Aerial Laser and Photogrammetry Survey of Dublin City Collection Record — Laefer et al. (2017). *New York University*. [DOI](https://doi.org/10.17609/N8MQ0N) · [survey data](https://ultraviolet.library.nyu.edu/records/aqjnq-6c976)
- **DublinCity: Annotated LiDAR Point Cloud and Its Applications** — Zolanvari et al. (2019). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.1909.03613) · [arXiv](https://arxiv.org/abs/1909.03613) · [archived dataset description](https://web.archive.org/web/20260512095307/https://v-sense.scss.tcd.ie/dublincity/) — The NYU survey provides the raw point cloud. The archived page describes the annotations.
- **GauU-Scene: A Scene Reconstruction Benchmark on Large Scale 3D Reconstruction Dataset Using Gaussian Splatting** — Xiong et al. (2024). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.2401.14032) · [arXiv](https://arxiv.org/abs/2401.14032) · [data access](https://saliteta.github.io/CUHKSZ_SMBU/) · [alignment code](https://github.com/saliteta/lidar_SfM_alignment)
- **UAVScenes: A Multi-Modal Dataset for UAVs** — Wang et al. (2025). *ICCV*. [DOI](https://doi.org/10.1109/iccv51701.2025.02688) · [arXiv](https://arxiv.org/abs/2507.22412) · [code](https://github.com/sijieaaa/UAVScenes) · [data subset](https://huggingface.co/datasets/sijieaaa/UAVScenes) · [all downloads](https://github.com/sijieaaa/UAVScenes#download)

### Computer vision benchmarks

Table 5 compares the benchmarks below. [7-Scenes](#scene-coordinates-and-correspondence-filtering) appears with the camera relocalization papers in Section 3.2.

- **CO3D / CO3Dv2** · Common Objects in 3D: Large-Scale Learning and Evaluation of Real-Life 3D Category Reconstruction — Reizenstein et al. (2021). *ICCV*. [DOI](https://doi.org/10.1109/iccv48922.2021.01072) · [tools](https://github.com/facebookresearch/co3d) · [data](https://github.com/facebookresearch/co3d#download-the-dataset)
- **ScanNet: Richly-Annotated 3D Reconstructions of Indoor Scenes** — Dai et al. (2017). *CVPR*. [DOI](https://doi.org/10.1109/cvpr.2017.261) · [code](https://github.com/ScanNet/ScanNet) · [data](http://www.scan-net.org/)
- **ScanNet++: A High-Fidelity Dataset of 3D Indoor Scenes** — Yeshwanth et al. (2023). *ICCV*. [DOI](https://doi.org/10.1109/iccv51070.2023.00008) · [code](https://github.com/scannetpp/scannetpp) · [data](https://kaldir.vc.in.tum.de/scannetpp/)
- **MegaDepth: Learning Single-View Depth Prediction from Internet Photos** — Li & Snavely (2018). *CVPR*. [DOI](https://doi.org/10.1109/cvpr.2018.00218) · [code](https://github.com/zhengqili/MegaDepth) · [data](https://www.cs.cornell.edu/projects/megadepth/)
- **ETH3D** · A Multi-View Stereo Benchmark with High-Resolution Images and Multi-Camera Videos — Schöps et al. (2017). *CVPR*. [DOI](https://doi.org/10.1109/cvpr.2017.272) · [data](https://www.eth3d.net/datasets)
- **IMC Phototourism** · Image Matching across Wide Baselines: From Paper to Practice — Jin et al. (2021). *IJCV*. [DOI](https://doi.org/10.1007/s11263-020-01385-0) · [code](https://github.com/ubc-vision/image-matching-benchmark) · [IMC data](https://www.cs.ubc.ca/research/image-matching-challenge/current/data/)
- **Tanks and Temples: Benchmarking Large-Scale Scene Reconstruction** — Knapitsch et al. (2017). *ACM TOG*. [DOI](https://doi.org/10.1145/3072959.3073599) · [code](https://github.com/isl-org/TanksAndTemples) · [data](https://www.tanksandtemples.org/download/)
- **DTU** · Large Scale Multi-View Stereopsis Evaluation — Jensen et al. (2014). *CVPR*. [DOI](https://doi.org/10.1109/cvpr.2014.59) · [data](https://roboimagedata.compute.dtu.dk/)
- **DTU** · Large-Scale Data for Multiple-View Stereopsis — Aanæs et al. (2016). *IJCV*. [DOI](https://doi.org/10.1007/s11263-016-0902-9) · [data](https://roboimagedata.compute.dtu.dk/)
- **Map-Free Visual Relocalization: Metric Pose Relative to a Single Image** — Arnold et al. (2022). *ECCV*. [DOI](https://doi.org/10.1007/978-3-031-19769-7_40) · [project](https://nianticspatial.com/research/map-free) · [code](https://github.com/nianticlabs/map-free-reloc) · [data](https://nianticspatial.com/research/map-free/dataset)

### Additional datasets for reconstruction and view synthesis

- **Sintel** · A Naturalistic Open Source Movie for Optical Flow Evaluation — Butler et al. (2012). *ECCV*. [DOI](https://doi.org/10.1007/978-3-642-33783-3_44) · [data](https://sintel.is.tue.mpg.de/)
- **RealEstate10K** · Stereo Magnification: Learning View Synthesis Using Multiplane Images — Zhou et al. (2018). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.1805.09817) · [arXiv](https://arxiv.org/abs/1805.09817) · [project](https://people.eecs.berkeley.edu/~tinghuiz/projects/mpi/) · [code](https://github.com/google/stereo-magnification) · [data](https://google.github.io/realestate10k/download.html)
- **AerialMegaDepth: Learning Aerial-Ground Reconstruction and View Synthesis** — Vuong et al. (2025). *CVPR*. [DOI](https://doi.org/10.1109/cvpr52734.2025.02019) · [arXiv](https://arxiv.org/abs/2504.13157) · [project](https://aerial-megadepth.github.io/) · [code](https://github.com/kvuong2711/aerial-megadepth) · [data](https://huggingface.co/datasets/kvuong2711/aerialmegadepth)
- **Olbedo: An Albedo and Shading Aerial Dataset for Large-Scale Outdoor Environments** — Song et al. (2026). *CVPR*. [paper](https://openaccess.thecvf.com/content/CVPR2026/html/Song_Olbedo_An_Albedo_and_Shading_Aerial_Dataset_for_Large-Scale_Outdoor_CVPR_2026_paper.html) · [arXiv](https://arxiv.org/abs/2602.22025) · [project](https://gdaosu.github.io/olbedo/) · [code](https://github.com/GDAOSU/Olbedo) · [data](https://huggingface.co/datasets/GDAOSU/Olbedo) · [models](https://huggingface.co/GDAOSU/Olbedo) · [demo](https://huggingface.co/spaces/GDAOSU/olbedo)

### Accuracy assessment and aerial reconstruction

- **ASPRS Positional Accuracy Standards for Digital Geospatial Data, Edition 2, Version 2** — ASPRS (2024). *ASPRS*. [DOI](https://doi.org/10.14358/ASPRS.PAS.2024)
- **An Evaluation of DUSt3R/MASt3R/VGGT 3D Reconstruction on Photogrammetric Aerial Blocks** — Wu et al. (2025). *Geo-spatial Information Science*. [DOI](https://doi.org/10.1080/10095020.2025.2597491) · [data](https://usegeo.fbk.eu/data)
- **Surveys on Feed-Forward 3R Methods for High-Resolution Photogrammetric Images via Image Divide-and-Conquer Strategy** — Shen et al. (2025). *ISPRS Archives*. [DOI](https://doi.org/10.5194/isprs-archives-XLVIII-1-W5-2025-109-2025)
- **Assessing the Reconstruction Potential of 3D Vision Foundation Models for Oblique Photogrammetry** — Wang et al. (2026). *ISPRS Annals*. [DOI](https://doi.org/10.5194/isprs-annals-XI-2-2026-821-2026)
- **Multi-Sensor Verification of Rapid UAV Bridge Reconstruction: Onboard RTK and Laser Ranging Expose a Depth-Scale Bias Hidden by Image Consistency** — Chen et al. (2026). *Sensors*. [DOI](https://doi.org/10.3390/s26237558) · [code and results](https://github.com/AYYCIAL/bridgerecon) · [data statement](https://github.com/AYYCIAL/bridgerecon#data-availability) — The original UAV images require permission.

[↑ Contents](#contents)

## 6. Photogrammetric practice

### Feature matching across viewpoints

- **Analysis of LightGlue Matching for Robust TIN-Based UAV Image Mosaicking** — Kim et al. (2025). *Remote Sensing*. [DOI](https://doi.org/10.3390/rs17223767)
- **To Glue or Not to Glue? Classical vs Learned Image Matching for Mobile Mapping Cameras to Textured Semantic 3D Building Models** — Gaisbauer et al. (2025). *ISPRS Annals*. [DOI](https://doi.org/10.5194/isprs-annals-x-1-w2-2025-35-2025) · [code](https://github.com/simBauer/To_Glue_or_not_to_Glue)
- **Aerial-Ground Image Feature Matching via 3D Gaussian Splatting-Based Intermediate View Rendering** — Yu et al. (2026). *Geo-spatial Information Science*. [DOI](https://doi.org/10.1080/10095020.2026.2658226) · [datasets](https://github.com/saedrna/RenderMatch#dataset)

### Applications and sensor integration

- **TSC-Net: A Roadside Tree Structure Parameter Computation Network Using Street-View Images** — Long et al. (2026). *Geo-spatial Information Science*. [DOI](https://doi.org/10.1080/10095020.2026.2626665) · [code](https://github.com/WHU-USI3DV/TSC-Net) · [test data](https://github.com/WHU-USI3DV/TSC-Net#-datasets)
- **Real-Time Visual–Inertial Indoor 3D Reconstruction with Inertial Token Injection and Topology-Guided Elastic Correction for Artifact Suppression** — Zhao et al. (2026). *Geo-spatial Information Science*. [DOI](https://doi.org/10.1080/10095020.2026.2740400)
- **MASt3R-Fusion: Integrating Feed-Forward Visual Model with IMU, GNSS for High-Functionality SLAM** — Zhou et al. (2026). *ISPRS J. Photogramm. Remote Sens.* [DOI](https://doi.org/10.1016/j.isprsjprs.2026.06.022) · [code](https://github.com/GREAT-WHU/MASt3R-Fusion) · [Wuhan data](https://github.com/GREAT-WHU/MASt3R-Fusion#run-on-wuhan-dataset-v--i--g)

[↑ Contents](#contents)

## 7. Future research directions

### High-resolution processing and uncertainty quantification

- **Real-Time Bundle Adjustment for Ultra-High-Resolution UAV Imagery Using Adaptive Patch-Based Feature Tracking** — Iz et al. (2025). *arXiv*. [DOI](https://doi.org/10.48550/arXiv.2511.06152) · [arXiv](https://arxiv.org/abs/2511.06152)
- **A Critical Analysis of Internal Reliability for Uncertainty Quantification of Dense Image Matching in Multi-View Stereo** — Huang & Qin (2023). *ISPRS Annals*. [DOI](https://doi.org/10.5194/isprs-annals-X-1-W1-2023-517-2023)
- **Uncertainty Estimation for Photogrammetric Point Clouds of UAV Imagery** — Huang & Qin (2025). *ISPRS Archives*. [DOI](https://doi.org/10.5194/isprs-archives-xlviii-g-2025-657-2025)
- **Error propagation** · Uncertainty Quantification Framework for Aerial and UAV Photogrammetry through Error Propagation — Huang & Qin (2026b). *ISPRS J. Photogramm. Remote Sens.* [DOI](https://doi.org/10.1016/j.isprsjprs.2026.04.047) · [Python code](https://github.com/GDAOSU/UncertaintyQuantification) · [UseGeo data](https://usegeo.fbk.eu/data) · [examples](https://github.com/GDAOSU/UncertaintyQuantification#-examples) · [Dortmund data](https://github.com/3DOM-FBK/NeRFBK)

### Evaluation across flight altitudes

- **Sky2Ground: A Benchmark for Site Modeling under Varying Altitude** — Wang et al. (2026). *CVPR*. [paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Sky2Ground_A_Benchmark_for_Site_Modeling_under_Varying_Altitude_CVPR_2026_paper.html) · [project](https://sky2ground2026.github.io/sky2ground/) · [code](https://github.com/zhyw86/Sky2Ground) · [data](https://huggingface.co/datasets/letsGoBlind/Sky2Ground)

[↑ Contents](#contents) · [Cite this review](#citation)

## Contributing

To report a broken link or suggest a correction, [open an issue](https://github.com/DebaoHuang/awesome-sfm-review/issues/new) with the paper title and the relevant link.

## License

This list is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The linked papers, datasets and software retain their respective licenses.
