# Awesome SfM Review

> Companion resource list for the review paper
> **"Structure-from-Motion from Classical Geometry to Feed-Forward Reconstruction: A Review from the Photogrammetric Perspective"**
> by Debao Huang, Rongjun Qin (in preparation)

Papers, datasets, and open-source tools organized by the manuscript's section structure. Each entry uses the paper's full title and links to arXiv / DOI, official code, and project page where available.

---

## Contents

- [1. Introduction: Foundational SfM Works & Surveys](#1-introduction-foundational-sfm-works--surveys)
- [2. Classical SfM Fundamentals](#2-classical-sfm-fundamentals)
  - [2.1 Feature Detection and Matching (Classical)](#21-feature-detection-and-matching-classical)
  - [2.2 Camera Models and Calibration](#22-camera-models-and-calibration)
  - [2.3 SfM Reconstruction and Bundle Adjustment](#23-sfm-reconstruction-and-bundle-adjustment)
  - [2.4 Georeferencing](#24-georeferencing)
- [3. Deep Learning as Module-Level Replacements](#3-deep-learning-as-module-level-replacements)
  - [3.1 DL Feature Detection and Matching](#31-dl-feature-detection-and-matching)
  - [3.2 DL Pose Estimation](#32-dl-pose-estimation)
  - [3.3 Hybrid SfM with Learned Priors](#33-hybrid-sfm-with-learned-priors)
- [4. End-to-End and Feed-Forward SfM](#4-end-to-end-and-feed-forward-sfm)
  - [4.1 End-to-End Differentiable SfM](#41-end-to-end-differentiable-sfm)
  - [4.2 DUSt3R Family](#42-dust3r-family)
  - [4.3 VGGT Family and Related](#43-vggt-family-and-related)
  - [4.4 Dynamic and SLAM Variants](#44-dynamic-and-slam-variants)
- [5. Benchmark Datasets](#5-benchmark-datasets)
  - [5.1 Photogrammetric Benchmarks](#51-photogrammetric-benchmarks)
  - [5.2 Computer Vision Benchmarks](#52-computer-vision-benchmarks)
- [6. Open-Source SfM Pipelines](#6-open-source-sfm-pipelines)
- [7. Evaluation on Photogrammetric Data](#7-evaluation-on-photogrammetric-data)

---

## 1. Introduction: Foundational SfM Works & Surveys

### Origins

- **The interpretation of structure from motion** — Ullman, 1979. *Proc. Royal Society B.* [[DOI]](https://doi.org/10.1098/rspb.1979.0006)
- **The interpretation of visual motion** — Ullman, 1977. *MIT, PhD thesis.*
- **The kinetic depth effect** — Wallach & O'Connell, 1953. *J. Experimental Psychology.*
- **Structure from motion: origins and originality** — Granshaw, 2018. *The Photogrammetric Record.*
- **Shape and motion from image streams under orthography: a factorization method** — Tomasi & Kanade, 1992. *IJCV.*
- **A computer algorithm for reconstructing a scene from two projections** — Longuet-Higgins, 1981. *Nature.*
- **In defense of the eight-point algorithm** — Hartley, 1997. *IEEE TPAMI.*
- **Multiple view geometry in computer vision** — Hartley & Zisserman, 2003. *Cambridge University Press.*
- **Bundle adjustment — a modern synthesis** — Triggs, McLauchlan, Hartley, Fitzgibbon, 2000. *Vision Algorithms Workshop.*

### Foundational SfM systems

- **Photo tourism: exploring photo collections in 3D** — Snavely, Seitz, Szeliski, 2006. *SIGGRAPH.*
- **Modeling the world from internet photo collections** — Snavely, Seitz, Szeliski, 2008. *IJCV.*
- **Building Rome in a day** — Agarwal, Furukawa, Snavely, Simon, Curless, Seitz, Szeliski, 2011. *CACM.*
- **Building Rome on a cloudless day** — Frahm et al., 2010. *ECCV.*
- **Reconstructing the world\* in six days\* (as captured by the Yahoo 100 million image dataset)** — Heinly, Schönberger, Dunn, Frahm, 2015. *CVPR.*

### SfM surveys

- **A survey of structure from motion** — Özyeşil, Voroninski, Basri, Singer, 2017. *Acta Numerica.*
- **A taxonomy of structure from motion methods** — Arrigoni, 2025. [[arXiv:2505.15814]](https://arxiv.org/abs/2505.15814)
- **Efficient structure from motion for large-scale UAV images: A review and a comparison of SfM tools** — Jiang, Jiang, Jiang, 2020. *ISPRS J. Photogrammetry and Remote Sensing.*
- **Structure from motion photogrammetry in forestry: A review** — Iglhaut, Cabo, Puliti, Piermattei, O'Connor, Rosette, 2019. *Current Forestry Reports.*
- **Applications of structure from motion: a survey** — Wei, Kang, Yang, Wu, 2013. *J. Zhejiang University SCIENCE C.*
- **A comparative analysis of SIFT, SURF, KAZE, AKAZE, ORB, and BRISK** — Tareen & Saleem, 2018. *iCoMET.*

### Related SLAM surveys

- **A comprehensive survey of visual SLAM algorithms** — Macario Barros, Michel, Moline, Corre, Carrel, 2022. *Robotics.*
- **Visual SLAM algorithms: A survey from 2010 to 2016** — Taketomi, Uchiyama, Ikeda, 2017. *IPSJ.*
- **Past, present, and future of simultaneous localization and mapping: Toward the robust-perception age** — Cadena et al., 2017. *IEEE T-RO.*

---

## 2. Classical SfM Fundamentals

### 2.1 Feature Detection and Matching (Classical)

#### Detectors / descriptors

- **A combined corner and edge detector** — Harris & Stephens, 1988. *Alvey Vision Conf.*
- **Distinctive image features from scale-invariant keypoints** — Lowe, 2004. *IJCV.*
- **Object recognition from local scale-invariant features** — Lowe, 1999. *ICCV.*
- **Surf: Speeded up robust features** — Bay, Tuytelaars, Van Gool, 2006. *ECCV.*
- **Machine learning for high-speed corner detection** — Rosten & Drummond, 2006. *ECCV.*
- **Brief: Binary robust independent elementary features** — Calonder, Lepetit, Strecha, Fua, 2010. *ECCV.*
- **ORB: An efficient alternative to SIFT or SURF** — Rublee, Rabaud, Konolige, Bradski, 2011. *ICCV.*
- **BRISK: Binary robust invariant scalable keypoints** — Leutenegger, Chli, Siegwart, 2011. *ICCV.*
- **KAZE features** — Alcantarilla, Bartoli, Davison, 2012. *ECCV.*
- **Fast Explicit Diffusion for Accelerated Features in Nonlinear Scale Spaces** — Alcantarilla, Nuevo, Bartoli, 2013. *BMVC.*
- **A performance evaluation of local descriptors** — Mikolajczyk & Schmid, 2005. *IEEE TPAMI.*

#### Line / plane features

- **3D line mapping revisited** — Liu, Pautrat, Larsson, Pollefeys, 2023. *CVPR.*
- **Line-based structure from motion for urban environments** — Schindler, Krishnamurthy, Dellaert, 2006. *3DPVT.*
- **LSD: A fast line segment detector with a false detection control** — Von Gioi, Jakubowicz, Morel, Randall, 2008. *IEEE TPAMI.*
- **Structure-from-motion using lines: Representation, triangulation, and bundle adjustment** — Bartoli & Sturm, 2005. *CVIU.*
- **Robust plane-based structure from motion** — Zhou, Jin, Ma, 2012. *CVPR.*
- **Locally planar patch features for real-time structure from motion** — Molton, Davison, Reid, 2004. *BMVC.*
- **Motion and structure from motion in a piecewise planar environment** — Faugeras & Lustman, 1988. *IJPRAI.*

#### Image pair selection

- **Scalable recognition with a vocabulary tree** — Nister & Stewenius, 2006. *CVPR.*
- **Object retrieval with large vocabularies and fast spatial matching** — Philbin, Chum, Isard, Sivic, Zisserman, 2007. *CVPR.*
- **A vote-and-verify strategy for fast spatial verification in image retrieval** — Schönberger, Price, Sattler, Frahm, Pollefeys, 2017. *ACCV.*
- **GraphMatch: Efficient large-scale graph construction for structure from motion** — Cui, Gao, Shen, Hu, Quan, 2017. *3DV.*
- **View-graph selection framework for SfM** — Shah, Srivastava, Narayanan, 2018. *ECCV.*
- **Efficient SFM for large-scale UAV images based on graph-indexed BoW and parallel-constructed BA optimization** — Liu, Gao, Jiang, Jiang, 2022. *Remote Sensing.*
- **Graph-based consistent matching for structure-from-motion** — Shen, Zhu, Fang, Wang, Quan, 2016. *ECCV.*
- **Large-scale image retrieval with attentive deep local features** — Noh, Araujo, Sim, Weyand, Han, 2017. *ICCV.*

### 2.2 Camera Models and Calibration

- **Decentred lens-systems** — Conrady, 1919. *Monthly Notices of the Royal Astronomical Society.*
- **Decentering distortion of lenses** — Brown, 1966. *Photogrammetric Engineering.*
- **Close-range camera calibration** — Brown, 1971. *Photogrammetric Engineering.*
- **A rational algebraic formulation of the problem of relative orientation** — Thompson, 1959. *The Photogrammetric Record.*
- **Analytical self-calibration** — Kenefick, 1972. *Photogrammetric Engineering.*
- **The bundle adjustment — progress and prospect** — Brown, 1976. *XIII Congress of the ISPRS, Helsinki.*
- **Digital camera self-calibration** — Fraser, 1997. *ISPRS J. Photogrammetry and Remote Sensing.* [[DOI]](https://doi.org/10.1016/S0924-2716(97)00005-1)
- **A flexible new technique for camera calibration** — Zhang, 2000. *IEEE TPAMI.*

### 2.3 SfM Reconstruction and Bundle Adjustment

#### Fundamentals

- **Observations and least squares** — Mikhail & Ackermann, 1976.
- **Close-range photogrammetry and 3D imaging** — Luhmann, Robson, Kyle, Boehm, 2023. *Walter de Gruyter.*
- **A method for the solution of certain non-linear problems in least squares** — Levenberg, 1944. *Quart. Appl. Math.*
- **An algorithm for least-squares estimation of nonlinear parameters** — Marquardt, 1963. *SIAM J. Appl. Math.*
- **A testing procedure for use in geodetic networks** — Baarda, 1968. *Netherlands Geodetic Commission.*
- **ASPRS positional accuracy standards for digital geospatial data** — ASPRS, 2024.

#### Two-view geometry and minimal solvers

- **An efficient solution to the five-point relative pose problem** — Nistér, 2004. *IEEE TPAMI.*
- **Random sample consensus: a paradigm for model fitting with applications to image analysis and automated cartography** — Fischler & Bolles, 1981. *CACM.*
- **Complete solution classification for the perspective-three-point problem** — Gao, Hou, Tang, Cheng, 2003. *IEEE TPAMI.*
- **An analytic solution for the perspective 4-point problem** — Horaud, Conio, Leboulleux, Lacolle, 1989. *CVGIP.*
- **EPnP: An accurate O(n) solution to the PnP problem** — Lepetit, Moreno-Noguer, Fua, 2009. *IJCV.*
- **A robust O(n) solution to the perspective-n-point problem** — Li, Xu, Xie, 2012. *IEEE TPAMI.*
- **Direct linear transformation from comparator coordinates into object space coordinates in close-range photogrammetry** — Abdel-Aziz & Karara, 1971.
- **Determining an initial image pair for fixing the scale of a 3D reconstruction from an image sequence** — Beder & Steffen, 2006. *DAGM.*

#### Incremental SfM

- **Structure-from-motion revisited** (COLMAP) — Schönberger & Frahm, 2016. *CVPR.* [[code]](https://github.com/colmap/colmap) [[site]](https://colmap.github.io/)
- **Towards linear-time incremental structure from motion** — Wu, 2013. *3DV.*
- **Scene reconstruction and visualization from internet photo collections** — Snavely, 2008. *PhD thesis, University of Washington.*

#### Global SfM

- **Efficient and robust large-scale rotation averaging** — Chatterjee & Govindu, 2013. *ICCV.*
- **Robust rotation and translation estimation in multiview reconstruction** — Martinec & Pajdla, 2007. *CVPR.*
- **Global fusion of relative motions for robust, accurate and scalable structure from motion** — Moulon, Monasse, Marlet, 2013. *ICCV.*
- **Robust global translations with 1DSfM** — Wilson & Snavely, 2014. *ECCV.*
- **Combining two-view constraints for motion estimation** — Govindu, 2001. *CVPR.*
- **Global structure-from-motion by similarity averaging** — Cui, Gao, Shen, Hu, Quan, 2015. *ICCV.*
- **Global structure-from-motion revisited** (GLOMAP) — Pan, Baráth, Pollefeys, Schönberger, 2024. *ECCV.* [[arXiv:2407.20219]](https://arxiv.org/abs/2407.20219) [[code]](https://github.com/colmap/glomap)

#### Hierarchical SfM

- **Improving the efficiency of hierarchical structure-and-motion** — Gherardi, Farenzena, Fusiello, 2010. *CVPR.*
- **Structure-and-motion pipeline on a hierarchical cluster tree** — Farenzena, Fusiello, Gherardi, 2009. *ICCV Workshops.*
- **Efficient structure from motion by graph optimization** — Havlena, Torii, Pajdla, 2010. *ECCV.*

#### Solvers and downstream

- **Ceres solver: Tutorial & reference** — Agarwal, Mierle et al., 2012. [[code]](https://github.com/ceres-solver/ceres-solver)
- **g²o: A general framework for graph optimization** — Kümmerle, Grisetti, Strasdat, Konolige, Burgard, 2011. *ICRA.* [[code]](https://github.com/RainerKuemmerle/g2o)
- **NeRF: Representing scenes as neural radiance fields for view synthesis** — Mildenhall, Srinivasan, Tancik, Barron, Ramamoorthi, Ng, 2021. *CACM.*
- **3D Gaussian Splatting for real-time radiance field rendering** — Kerbl, Kopanas, Leimkühler, Drettakis, 2023. *ACM TOG.*

### 2.4 Georeferencing

- **'Structure-from-Motion' photogrammetry: A low-cost, effective tool for geoscience applications** — Westoby, Brasington, Glasser, Hambrey, Reynolds, 2012. *Geomorphology.*
- **Optimising UAV topographic surveys processed with structure-from-motion: Ground control quality, quantity and bundle adjustment** — James, Robson, d'Oleire-Oltmanns, Niethammer, 2017. *Geomorphology.*
- **Evaluating the potential of post-processing kinematic (PPK) georeferencing for UAV-based structure-from-motion (SfM) photogrammetry and surface change detection** — Zhang, Aldana-Jague, Clapuyt, Wilken, Vanacker, Van Oost, 2019. *Earth Surface Dynamics.*
- **Accuracy assessment of real-time kinematics (RTK) measurements on unmanned aerial vehicles (UAV) for direct geo-referencing** — Ekaso, Nex, Kerle, 2020. *Geo-spatial Information Science.*
- **Optimising UAV data acquisition and processing for photogrammetry: a review** — Pargieła, 2023. *Geomatics and Environmental Engineering.*
- **Optimization of ground control point (GCP) configuration for unmanned aerial vehicle (UAV) survey using structure from motion (SFM)** — Villanueva & Blanco, 2019. *ISPRS Archives.* [[DOI]](https://doi.org/10.5194/isprs-archives-XLII-4-W12-167-2019)
- **Influences of the Ground Control Point (GCP) configuration on the UAV-derived Structure from Motion (SfM) in the coastal environment** — Luppichini, Paterni, Berton, Casarosa, Bini, 2025. *Earth Science Informatics.*
- **Direct georeferencing with on-board navigation components of light weight UAV platforms** — Pfeifer, Glira, Briese, 2012. *ISPRS Archives.*
- **Enhancing direct georeferencing using real-time kinematic UAVs and structure from motion-based photogrammetry for large-scale infrastructure** — Han & Han, 2024. *Drones.*
- **Accuracy assessment of post-processing kinematic georeferencing based on uncrewed aerial vehicle-based structures from motion multi-view stereo photogrammetry** — Hayamizu, 2024. *Geographical Research.*
- **UAV photogrammetry accuracy assessment for corridor mapping based on the number and distribution of ground control points** — Ferrer-González, Agüera-Vega, Carvajal-Ramírez, Martínez-Carricondo, 2020. *Remote Sensing.*
- **UAV photogrammetry** — Eisenbeiß, 2009. *PhD thesis, ETH Zurich.*
- **Unmanned aerial systems for photogrammetry and remote sensing: A review** — Colomina & Molina, 2014. *ISPRS J. Photogrammetry and Remote Sensing.*

---

## 3. Deep Learning as Module-Level Replacements

### 3.1 DL Feature Detection and Matching

#### Learned detectors and descriptors

- **ImageNet classification with deep convolutional neural networks** — Krizhevsky, Sutskever, Hinton, 2012. *NeurIPS.*
- **TILDE: A temporally invariant learned detector** — Verdie, Yi, Fua, Lepetit, 2015. *CVPR.*
- **Discriminative learning of deep convolutional feature point descriptors** — Simo-Serra, Trulls, Ferraz, Kokkinos, Fua, Moreno-Noguer, 2015. *ICCV.*
- **LIFT: Learned invariant feature transform** — Yi, Trulls, Lepetit, Fua, 2016. *ECCV.*
- **SuperPoint: Self-supervised interest point detection and description** — DeTone, Malisiewicz, Rabinovich, 2018. *CVPR-W.* [[code]](https://github.com/magicleap/SuperPointPretrainedNetwork)
- **LF-Net: Learning local features from images** — Ono, Trulls, Fua, Yi, 2018. *NeurIPS.*
- **D2-Net: A trainable CNN for joint description and detection of local features** — Dusmanu, Rocco, Pajdla, Pollefeys, Sivic, Torii, Sattler, 2019. *CVPR.* [[code]](https://github.com/mihaidusmanu/d2-net)
- **R2D2: Reliable and repeatable detector and descriptor** — Revaud, De Souza, Humenberger, Weinzaepfel, 2019. *NeurIPS.* [[code]](https://github.com/naver/r2d2)
- **ASLFeat: Learning local features of accurate shape and localization** — Luo, Zhou, Bai, Chen, Shen, Wang, Liu, Fang, Quan, 2020. *CVPR.* [[code]](https://github.com/lzx551402/ASLFeat)
- **ALIKE: Accurate and lightweight keypoint detection and descriptor extraction** — Zhao, Wu, Chen, Jia, Ding, Lu, Wang, 2022. *IEEE TMM.*
- **ALIKED: A lighter keypoint and descriptor extraction network via deformable transformation** — Zhao, Wu, Wang, Chen, Wang, Ma, 2023. *IEEE TIM.* [[code]](https://github.com/Shiaoming/ALIKED)
- **DISK: Learning local features with policy gradient** — Tyszkiewicz, Fua, Trulls, 2020. *NeurIPS.* [[code]](https://github.com/cvlab-epfl/disk)
- **XFeat: Accelerated features for lightweight image matching** — Potje, Cadar, Araujo, Martins, Nascimento, 2024. *CVPR.* [[code]](https://github.com/verlab/accelerated_features)

#### Learned matchers

- **SuperGlue: Learning feature matching with graph neural networks** — Sarlin, DeTone, Malisiewicz, Rabinovich, 2020. *CVPR.* [[code]](https://github.com/magicleap/SuperGluePretrainedNetwork)
- **LightGlue: Local feature matching at light speed** — Lindenberger, Sarlin, Pollefeys, 2023. *ICCV.* [[code]](https://github.com/cvg/LightGlue)
- **OmniGlue: Generalizable feature matching with foundation model guidance** — Jiang, Karpur, Cao, Iliopoulou, Araujo, 2024. *CVPR.* [[code]](https://github.com/google-research/omniglue)

#### Detector-free matchers

- **Neighbourhood consensus networks** — Rocco, Cimpoi, Arandjelović, Torii, Pajdla, Sivic, 2018. *NeurIPS.*
- **Efficient neighbourhood consensus networks via submanifold sparse convolutions** — Rocco, Arandjelović, Sivic, 2020. *ECCV.*
- **Dual-resolution correspondence networks** — Li, Han, Rosa, Chen, Cai, Mikolajczyk, 2020. *NeurIPS.*
- **LoFTR: Detector-free local feature matching with transformers** — Sun, Shen, Wang, Bao, Zhou, 2021. *CVPR.* [[code]](https://github.com/zju3dv/LoFTR)
- **Quadtree attention for vision transformers** — Tang, Zhang, Liu, Yuille, 2022. *ICLR.*
- **ASpanFormer: Detector-free image matching with adaptive span transformer** — Chen, Zhang, Qiu, Shen, Fan, Sun, Wang, Luo, Chen, Quan, 2022. *ECCV.*
- **Efficient LoFTR: Semi-dense local feature matching with sparse-like speed** — Wang, He, Liu, Chen, Zhou, 2024. *CVPR.* [[code]](https://github.com/zju3dv/efficientloftr)
- **RDD: Robust feature detector and descriptor using deformable transformer** — Chen, Luo, Hu, Quan, Tan, 2025. *CVPR.*
- **RoMa: Robust dense feature matching** — Edstedt, Sun, Bökman, Wadenbäck, Felsberg, 2024. *CVPR.* [[code]](https://github.com/Parskatt/RoMa)
- **Attention is all you need** — Vaswani, Shazeer, Parmar, Uszkoreit, Jones, Gomez, Kaiser, Polosukhin, 2017. *NeurIPS.*

#### DL-based SfM with learned features

- **Detector-free structure from motion** — He, Pan, Shen, Li, Zhou, 2024. *CVPR.* [[code]](https://github.com/zju3dv/DetectorFreeSfM)
- **Doppelgangers: Learning to disambiguate images of similar structures** — Cai, Lin, Xu, Li, Wang, Kanazawa, Snavely, 2023. *ICCV.* [[code]](https://github.com/RuojinCai/Doppelgangers)
- **Doppelgangers++: Improved visual disambiguation with geometric 3D features** — Xiangli, Chen, Li, Snavely, 2025. *CVPR.*
- **Image matching across wide baselines: From paper to practice** — Jin, Mishkin, Mishchuk, Matas, Fua, Yi, Trulls, 2021. *IJCV.*

### 3.2 DL Pose Estimation

#### Absolute pose regression

- **PoseNet: A convolutional network for real-time 6-DoF camera relocalization** — Kendall, Grimes, Cipolla, 2015. *ICCV.* [[code]](https://github.com/alexgkendall/caffe-posenet)
- **Modelling uncertainty in deep learning for camera relocalization** — Kendall & Cipolla, 2016. *ICRA.*
- **Image-based localization using LSTMs for structured feature correlation** — Walch, Hazirbas, Leal-Taixé, Sattler, Hilsenbeck, Cremers, 2017. *ICCV.*
- **Geometry-aware learning of maps for camera localization** — Brahmbhatt, Gu, Kim, Hays, Kautz, 2018. *CVPR.*
- **Geometric loss functions for camera pose regression with deep learning** — Kendall & Cipolla, 2017. *CVPR.*
- **Understanding the limitations of CNN-based absolute camera pose regression** — Sattler, Zhou, Pollefeys, Leal-Taixé, 2019. *CVPR.*

#### Relative pose regression

- **Relative camera pose estimation using convolutional neural networks** — Melekhov, Ylioinas, Kannala, Rahtu, 2017. *ACIVS.*
- **RPNet: An end-to-end network for relative camera pose estimation** — En, Lechervy, Jurie, 2018. *ECCV Workshops.*
- **RelPose: Predicting probabilistic relative rotation for single objects in the wild** — Zhang, Sun, Jampani, Jacobs, 2022. *ECCV.*
- **RelPose++: Recovering 6D poses from sparse-view observations** — Lin, Jampani, Ramanan, Tulsiani, 2024. *3DV.*

#### Scene coordinate regression / learned SfM

- **Scene coordinate regression forests for camera relocalization in RGB-D images** — Shotton, Glocker, Zach, Izadi, Criminisi, Fitzgibbon, 2013. *CVPR.*
- **Visual camera re-localization from RGB and RGB-D images using DSAC** — Brachmann & Rother, 2021. *IEEE TPAMI.*
- **Accelerated coordinate encoding: Learning to relocalize in minutes using RGB and poses** — Brachmann, Cavallari, Prisacariu, 2023. *CVPR.* [[code]](https://github.com/nianticlabs/ace)

#### Correspondence classifiers

- **Learning two-view correspondences and geometry using order-aware network** — Zhang, Sun, Jiang, Jiang, Zhao, Zhang, Li, Fan, Quan, 2019. *ICCV.* [[code]](https://github.com/zjhthu/OANet)
- **Progressive correspondence pruning by consensus learning** — Zhao, Ge, Cai, Xu, Zhou, Wang, Wang, 2021. *ICCV.*

### 3.3 Hybrid SfM with Learned Priors

- **Pixel-perfect structure-from-motion with featuremetric refinement** — Lindenberger, Sarlin, Larsson, Pollefeys, 2021. *ICCV.* [[code]](https://github.com/cvg/pixel-perfect-sfm)
- **MP-SfM: Monocular surface priors for robust structure-from-motion** — Pataki, Sarlin, Pollefeys, Larsson, 2025. *CVPR.*
- **Depth Anything: Unleashing the power of large-scale unlabeled data** — Yang, Kang, Huang, Xu, Feng, Zhao, 2024. *CVPR.* [[code]](https://github.com/LiheYoung/Depth-Anything)
- **Depth Anything V2** — Yang, Kang, Huang, Zhao, Xu, Feng, Zhao, 2024. *NeurIPS.* [[code]](https://github.com/DepthAnything/Depth-Anything-V2)
- **Metric3D v2: A versatile monocular geometric foundation model for zero-shot metric depth and surface normal estimation** — Hu, Yin, Zhang, Chen, Li, Shen, Chin, 2024. *IEEE TPAMI.* [[code]](https://github.com/YvanYin/Metric3D)
- **DINOv2: Learning robust visual features without supervision** — Oquab et al., 2023. [[arXiv:2304.07193]](https://arxiv.org/abs/2304.07193)

---

## 4. End-to-End and Feed-Forward SfM

### 4.1 End-to-End Differentiable SfM

- **DeepSFM: Structure from motion via deep bundle adjustment** — Wei, Liu, Wang, Liu, 2020. *ECCV.*
- **VGGSfM: Visual geometry grounded deep structure from motion** — Wang, Karaev, Rupprecht, Novotny, 2024. *CVPR.* [[code]](https://github.com/facebookresearch/vggsfm)
- **FlowMap: High-quality camera poses, intrinsics, and depth via gradient descent** — Smith, Charatan, Hanocka, Tenenbaum, Torralba, Sitzmann, 2025. *3DV.* [[code]](https://github.com/dcharatan/flowmap)
- **Scene coordinate reconstruction: Posing of image collections via incremental learning of a relocalizer** (ACE0) — Brachmann, Wynn, Chen, Cavallari, Monszpart, Turmukhambetov, Prisacariu, 2024. *ECCV.* [[code]](https://github.com/nianticlabs/acezero)
- **PoseDiffusion: Solving pose estimation via diffusion-aided bundle adjustment** — Wang, Tan, Wang, Zhao, Tang, Wang, Black, 2023. *ICCV.*

### 4.2 DUSt3R Family

#### Core pairwise pointmap regression

- **DUSt3R: Geometric 3D vision made easy** — Wang, Leroy, Cabon, Chidlovskii, Revaud, 2024. *CVPR.* [[code]](https://github.com/naver/dust3r)
- **Grounding image matching in 3D with MASt3R** — Leroy, Cabon, Revaud, 2024. *ECCV.* [[code]](https://github.com/naver/mast3r)

#### Scalable SfM on top of MASt3R

- **MASt3R-SfM: A fully-integrated solution for unconstrained structure-from-motion** — Duisterhof, Zust, Weinzaepfel, Leroy, Cabon, Revaud, 2025. *3DV.* [[code]](https://github.com/naver/mast3r)
- **Light3R-SfM: Towards feed-forward structure-from-motion** — Elflein, Agostinho, Leal-Taixé, 2025. *CVPR.* [[project]](https://selflein.github.io/Light3R/)

#### Memory-based and incremental variants

- **3D reconstruction with spatial memory** (Spann3R) — Wang & Agapito, 2025. *3DV.* [[code]](https://github.com/HengyiWang/spann3r)
- **MUSt3R: Multi-view network for stereo 3D reconstruction** — Cabon, Stoffl, Leroy, Revaud, 2025. *CVPR.* [[code]](https://github.com/naver/must3r)
- **Continuous 3D perception model with persistent state** (CUT3R) — Wang, Zhang, Holynski, Efros, Kanazawa, 2025. *CVPR.* [[code]](https://github.com/CUT3R/CUT3R)
- **Fast3R: Towards 3D reconstruction of 1000+ images in one forward pass** — Yang, Ma, Sidhu, Shoemake, Jabri, Ning, Feichtenhofer, Straub, Newcombe, Girshick, 2025. *CVPR.* [[code]](https://github.com/facebookresearch/fast3r)

#### Auxiliary-input and pose-conditioned variants

- **Pow3R: Empowering unconstrained 3D reconstruction with camera and scene priors** — Jang, Weinzaepfel, Leroy, Agapito, Revaud, 2025. *CVPR.*

### 4.3 VGGT Family and Related

#### Core parallel transformer

- **VGGT: Visual Geometry Grounded Transformer** — Wang, Chen, Karaev, Vedaldi, Rupprecht, Novotny, 2025. *CVPR.* [[code]](https://github.com/facebookresearch/vggt)

#### Acceleration and scaling

- **VGG-T³: Offline feed-forward 3D reconstruction at scale** — Elflein et al., 2026. [[arXiv:2602.23361]](https://arxiv.org/abs/2602.23361) [[project]](https://research.nvidia.com/labs/dvl/projects/vgg-ttt/)
- **FastVGGT: Training-free acceleration of visual geometry transformer** — Shen, Zhang, Qu, Zheng, Ji, Zhang, Cao, 2025. [[arXiv:2509.02560]](https://arxiv.org/abs/2509.02560)
- **Faster VGGT with block-sparse global attention** — Wang et al., 2025. [[arXiv:2509.07120]](https://arxiv.org/abs/2509.07120)
- **VGGT-Long: Chunk it, Loop it, Align it — Pushing VGGT's Limits on Kilometer-scale Long RGB Sequences** — Deng, Ti, Xu, Yang, Xie, 2025. [[arXiv:2507.16443]](https://arxiv.org/abs/2507.16443)

#### Permutation-equivariant and factored variants

- **π³: Scalable Permutation-Equivariant Visual Geometry Learning** — Wang, Zhou, Zhu, Chang, Zhou, Li, Chen, Pang, Shen, He, 2025. [[arXiv:2507.13347]](https://arxiv.org/abs/2507.13347) [[code]](https://github.com/yyfz/Pi3)
- **MapAnything: Universal Feed-Forward Metric 3D Reconstruction** — Keetha et al., 2026. *3DV.* [[arXiv:2509.13414]](https://arxiv.org/abs/2509.13414) [[code]](https://github.com/facebookresearch/map-anything)
- **AMB3R: Accurate Feed-forward Metric-scale 3D Reconstruction with Backend** — Wang & Agapito, 2025. [[arXiv:2511.20343]](https://arxiv.org/abs/2511.20343)

### 4.4 Dynamic and SLAM Variants

- **MonST3R: A simple approach for estimating geometry in the presence of motion** — Zhang, Herrmann, Hur, Jampani, Cole, Sun, Yang, 2024. [[arXiv:2410.03825]](https://arxiv.org/abs/2410.03825)
- **MV-DUSt3R+: Single-stage scene reconstruction from sparse views in 2 seconds** — Tang et al., 2025. *CVPR.*
- **MASt3R-SLAM: Real-time dense SLAM with 3D reconstruction priors** — Murai, Dexheimer, Davison, 2025. *CVPR.*
- **SLAM3R: Real-time dense scene reconstruction from monocular RGB videos** — Liu, Dong, Wang, Yin, Yang, Fan, Chen, 2025. *CVPR.*

---

## 5. Benchmark Datasets

### 5.1 Photogrammetric Benchmarks

- **UseGeo — A UAV-based multi-sensor dataset for geospatial research** — Nex, Stathopoulou, Remondino, Yang, Madhuanand, Yogender, Alsadik, Weinmann, Jutzi, Qin, 2024. *ISPRS Open J. Photogrammetry and Remote Sensing.* [[DOI]](https://doi.org/10.1016/j.ophoto.2024.100070)
- **ISPRS benchmark for multi-platform photogrammetry** — Nex, Gerke, Remondino, Przybilla, Bäumker, Zurhorst, 2015. *ISPRS Annals.*
- **Benchmarking high density image matching for oblique airborne imagery** — Cavegn, Haala, Nebiker, Rothermel, Tutzauer, 2014. *ISPRS Archives.*
- **The ISPRS benchmark on urban object classification and 3D building reconstruction** — Rottensteiner, Sohn, Jung, Gerke, Baillard, Benitez, Breitkopf, 2012. *ISPRS Annals.* [[DOI]](https://doi.org/10.5194/isprsannals-I-3-293-2012)
- **DublinCity: Annotated LiDAR point cloud and its applications** — Zolanvari, Ruano, Rana, Cummins, da Silva, Rahbar, Smolic, 2019. *BMVC.* [[arXiv:1909.03613]](https://arxiv.org/abs/1909.03613)
- **2015 aerial laser and photogrammetry survey of Dublin city collection record** — Laefer, Abuwarda, Vo, Truong-Hong, Gharibi, 2017.
- **The Hessigheim 3D (H3D) benchmark on semantic segmentation of high-resolution 3D point clouds and textured meshes from UAV LiDAR and Multi-View-Stereo** — Kölle, Laupheimer, Schmohl, Haala, Rottensteiner, Wegner, Ledoux, 2021. *ISPRS Open J.* [[DOI]](https://doi.org/10.1016/j.ophoto.2021.100001)
- **GauU-scene: A scene reconstruction benchmark on large scale 3D reconstruction dataset using Gaussian splatting** — Xiong, Li, Li, 2024. [[arXiv:2401.14032]](https://arxiv.org/abs/2401.14032)
- **UAVScenes: A multi-modal dataset for UAVs** — Wang, Li, Zhang, Yu, Yuan, She, Guo, Zheng, Howe, Chandra, Srijeyan, Sivadas, Aggarwal, Liu, Zhang, Chen, Jiang, Xie, Tay, 2025. *ICCV.*
- **Depth estimation and 3D reconstruction from UAV-borne imagery: Evaluation on the UseGeo dataset** — Hermann et al., 2024. *ISPRS Open J.*
- **Benchmarking the extraction of 3D geometry from UAV images with deep learning methods** — Nex, Zhang, Remondino, Farella, Qin, Zhang, 2023. *ISPRS Archives.*
- **AerialMegaDepth: Learning aerial-ground reconstruction and view synthesis** — Vuong, Khatri, Qin, Kanazawa, 2025. *CVPR.*

### 5.2 Computer Vision Benchmarks

- **Common objects in 3D: Large-scale learning and evaluation of real-life 3D category reconstruction** (CO3D / CO3Dv2) — Reizenstein, Shapovalov, Henzler, Sbordone, Labatut, Novotny, 2021. *ICCV.* [[code]](https://github.com/facebookresearch/co3d)
- **ScanNet: Richly-annotated 3D reconstructions of indoor scenes** — Dai, Chang, Savva, Halber, Funkhouser, Nießner, 2017. *CVPR.* [[site]](http://www.scan-net.org/)
- **ScanNet++: A high-fidelity dataset of 3D indoor scenes** — Yeshwanth, Liu, Nießner, Dai, 2023. *ICCV.* [[site]](https://kaldir.vc.in.tum.de/scannetpp/)
- **MegaDepth: Learning single-view depth prediction from internet photos** — Li & Snavely, 2018. *CVPR.* [[site]](https://www.cs.cornell.edu/projects/megadepth/)
- **A multi-view stereo benchmark with high-resolution images and multi-camera videos** (ETH3D) — Schöps, Schönberger, Galliani, Sattler, Schindler, Pollefeys, Geiger, 2017. *CVPR.* [[site]](https://www.eth3d.net/)
- **Tanks and Temples: Benchmarking large-scale scene reconstruction** — Knapitsch, Park, Zhou, Koltun, 2017. *ACM TOG.* [[site]](https://www.tanksandtemples.org/)
- **Large scale multi-view stereopsis evaluation** (DTU) — Jensen, Dahl, Vogiatzis, Tola, Aanæs, 2014. *CVPR.* [[site]](https://roboimagedata.compute.dtu.dk/)
- **Large-scale data for multiple-view stereopsis** (DTU extended) — Aanæs, Jensen, Vogiatzis, Tola, Dahl, 2016. *IJCV.*
- **Map-free visual relocalization: Metric pose relative to a single image** — Arnold, Pineda-Silva, Prisacariu, Agapito, 2022. *ECCV.* [[site]](https://research.nianticlabs.com/mapfree-reloc-benchmark)

---

## 6. Open-Source SfM Pipelines

| Name | Approach | License | Code |
|------|----------|---------|------|
| **COLMAP** | Incremental + global (via GLOMAP) | BSD-3 | [colmap/colmap](https://github.com/colmap/colmap) |
| **GLOMAP** | Global | BSD-3 | [colmap/glomap](https://github.com/colmap/glomap) |
| **OpenMVG** | Incremental + global | MPL-2.0 | [openMVG/openMVG](https://github.com/openMVG/openMVG) |
| **Meshroom (AliceVision)** | Incremental (GUI) | MPL-2.0 | [alicevision/Meshroom](https://github.com/alicevision/Meshroom) |
| **OpenDroneMap (ODM)** | Incremental | AGPL-3.0 | [OpenDroneMap/ODM](https://github.com/OpenDroneMap/ODM) |
| **OpenSfM** | Incremental | BSD-2 | [mapillary/OpenSfM](https://github.com/mapillary/OpenSfM) |
| **MicMac** | Incremental | CeCILL-B | [micmacIGN/micmac](https://github.com/micmacIGN/micmac) |

Key papers:

- **Structure-from-motion revisited** — Schönberger & Frahm, 2016. *CVPR.*
- **OpenMVG: Open Multiple View Geometry** — Moulon, Monasse, Perrot, Marlet, 2017. *RRPR.*
- **AliceVision Meshroom: An open-source 3D reconstruction pipeline** — Griwodz et al., 2021. *ACM MMSys.*
- **MicMac — a free, open-source solution for photogrammetry** — Rupnik, Daakir, Pierrot-Deseilligny, 2017. *Open Geospatial Data, Software and Standards.*
- **ODM — A command line toolkit to generate maps, point clouds, 3D models and DEMs from drone, balloon or kite images** — OpenDroneMap Authors, 2020.
- **OpenSfM — An open source Structure from Motion library** — Mapillary, 2014.
- **Agisoft Metashape user manual: Professional edition** — Agisoft, 2019.
- **Pix4D: Photogrammetry software for drone mapping** — Pix4D SA.
- **DJI Terra** — DJI Enterprise.

---

## 7. Evaluation on Photogrammetric Data

Recent studies evaluating DL / feed-forward SfM against photogrammetric standards:

- **An evaluation of DUSt3R/MASt3R/VGGT 3D reconstruction on photogrammetric aerial blocks** — Wu et al., 2025. *Geo-spatial Information Science.*
- **Analysis of LightGlue matching for robust TIN-based UAV image mosaicking** — Kim, Ban, Kim, Kim, 2025. *Remote Sensing.* [[DOI]](https://doi.org/10.3390/rs17223767)
- **AerialMegaDepth: Learning aerial-ground reconstruction and view synthesis** — Vuong et al., 2025. *CVPR.*
- **Benchmarking the extraction of 3D geometry from UAV images with deep learning methods** — Nex et al., 2023. *ISPRS Archives.*

---

## Citation

If you find this collection useful, please cite the review paper (to be updated once published):

```bibtex
@unpublished{huang2026sfmreview,
  title  = {Structure-from-Motion from Classical Geometry to Feed-Forward Reconstruction:
            A Review from the Photogrammetric Perspective},
  author = {Huang, Debao and Qin, Rongjun},
  note   = {Manuscript in preparation},
  year   = {2026}
}
```

## Contributing

Missing a paper or a broken link? Open an issue or pull request.

## License

This list is released under a Creative Commons Attribution 4.0 (CC-BY-4.0) license. Papers and software linked herein are the property of their respective authors.
