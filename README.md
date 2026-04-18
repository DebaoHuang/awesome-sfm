# Awesome SfM Review

> Companion resource list for the review paper
> **"Structure-from-Motion from Classical Geometry to Feed-Forward Reconstruction: A Review from the Photogrammetric Perspective"**
> by Debao Huang, Rongjun Qin (in preparation)

Papers, datasets, and open-source tools organized by the manuscript's section structure. Each entry links to the paper (publisher DOI preferred; arXiv only when no publisher version exists), official code, and project page where available.

---

## Contents

- [1. Introduction: Foundational SfM Works & Surveys](#1-introduction-foundational-sfm-works--surveys)
- [2. Classical SfM Fundamentals](#2-classical-sfm-fundamentals)
- [3. Deep Learning as Module-Level Replacements](#3-deep-learning-as-module-level-replacements)
- [4. End-to-End and Feed-Forward SfM](#4-end-to-end-and-feed-forward-sfm)
- [5. Benchmark Datasets](#5-benchmark-datasets)
- [6. Open-Source SfM Pipelines](#6-open-source-sfm-pipelines)
- [7. Evaluation on Photogrammetric Data](#7-evaluation-on-photogrammetric-data)

---

## 1. Introduction: Foundational SfM Works & Surveys

### Origins

- **The interpretation of structure from motion** — Ullman, 1979. *Proc. Royal Society B.* [[paper]](https://doi.org/10.1098/rspb.1979.0006)
- **The interpretation of visual motion** — Ullman, 1977. *MIT, PhD thesis.*
- **The kinetic depth effect** — Wallach & O'Connell, 1953. *J. Experimental Psychology.* [[paper]](https://doi.org/10.1037/h0056880)
- **Structure from motion: origins and originality** — Granshaw, 2018. *The Photogrammetric Record.* [[paper]](https://doi.org/10.1111/phor.12237)
- **Shape and motion from image streams under orthography: a factorization method** — Tomasi & Kanade, 1992. *IJCV.* [[paper]](https://doi.org/10.1007/BF00129684)
- **A computer algorithm for reconstructing a scene from two projections** — Longuet-Higgins, 1981. *Nature.* [[paper]](https://doi.org/10.1038/293133a0)
- **In defense of the eight-point algorithm** — Hartley, 1997. *IEEE TPAMI.* [[paper]](https://doi.org/10.1109/34.601246)
- **Multiple view geometry in computer vision** — Hartley & Zisserman, 2003. *Cambridge University Press.* [[paper]](https://doi.org/10.1017/CBO9780511811685)
- **Bundle adjustment — a modern synthesis** — Triggs, McLauchlan, Hartley, Fitzgibbon, 2000. *Vision Algorithms Workshop.* [[paper]](https://doi.org/10.1007/3-540-44480-7_21)

### Foundational SfM systems

- **Photo tourism: exploring photo collections in 3D** — Snavely, Seitz, Szeliski, 2006. *SIGGRAPH.* [[paper]](https://doi.org/10.1145/1179352.1141964) [[project]](https://phototour.cs.washington.edu/)
- **Modeling the world from internet photo collections** — Snavely, Seitz, Szeliski, 2008. *IJCV.* [[paper]](https://doi.org/10.1007/s11263-007-0107-3)
- **Building Rome in a day** — Agarwal, Furukawa, Snavely, Simon, Curless, Seitz, Szeliski, 2011. *CACM.* [[paper]](https://doi.org/10.1145/2001269.2001293)
- **Building Rome on a cloudless day** — Frahm et al., 2010. *ECCV.* [[paper]](https://doi.org/10.1007/978-3-642-15561-1_27)
- **Reconstructing the world in six days (as captured by the Yahoo 100 million image dataset)** — Heinly, Schönberger, Dunn, Frahm, 2015. *CVPR.* [[paper]](https://openaccess.thecvf.com/content_cvpr_2015/html/Heinly_Reconstructing_the_World_2015_CVPR_paper.html)

### SfM surveys

- **A survey of structure from motion** — Özyeşil, Voroninski, Basri, Singer, 2017. *Acta Numerica.* [[paper]](https://doi.org/10.1017/S096249291700006X)
- **A taxonomy of structure from motion methods** — Arrigoni, 2025. [[arXiv]](https://arxiv.org/abs/2505.15814)
- **Efficient structure from motion for large-scale UAV images: A review and a comparison of SfM tools** — Jiang, Jiang, Jiang, 2020. *ISPRS J.* [[paper]](https://doi.org/10.1016/j.isprsjprs.2020.04.016)
- **Structure from motion photogrammetry in forestry: A review** — Iglhaut, Cabo, Puliti, Piermattei, O'Connor, Rosette, 2019. *Current Forestry Reports.* [[paper]](https://doi.org/10.1007/s40725-019-00094-3)
- **Applications of structure from motion: a survey** — Wei, Kang, Yang, Wu, 2013. *J. Zhejiang University C.* [[paper]](https://doi.org/10.1631/jzus.CIDE1302)
- **A comparative analysis of SIFT, SURF, KAZE, AKAZE, ORB, and BRISK** — Tareen & Saleem, 2018. *iCoMET.* [[paper]](https://doi.org/10.1109/ICOMET.2018.8346440)
- **A survey on feed-forward 3D reconstruction** — Zhang et al., 2025. [[arXiv]](https://arxiv.org/abs/2507.14501)

### Related SLAM surveys

- **A comprehensive survey of visual SLAM algorithms** — Macario Barros, Michel, Moline, Corre, Carrel, 2022. *Robotics.* [[paper]](https://doi.org/10.3390/robotics11010024)
- **Visual SLAM algorithms: A survey from 2010 to 2016** — Taketomi, Uchiyama, Ikeda, 2017. *IPSJ Trans. Computer Vision and Applications.* [[paper]](https://doi.org/10.1186/s41074-017-0027-2)
- **Past, present, and future of simultaneous localization and mapping: Toward the robust-perception age** — Cadena et al., 2017. *IEEE T-RO.* [[paper]](https://doi.org/10.1109/TRO.2016.2624754)

---

## 2. Classical SfM Fundamentals

### 2.1 Feature Detection and Matching (Classical)

#### Detectors / descriptors

- **A combined corner and edge detector** — Harris & Stephens, 1988. *Alvey Vision Conf.* [[paper]](https://doi.org/10.5244/C.2.23)
- **Distinctive image features from scale-invariant keypoints** — Lowe, 2004. *IJCV.* [[paper]](https://doi.org/10.1023/B:VISI.0000029664.99615.94)
- **Object recognition from local scale-invariant features** — Lowe, 1999. *ICCV.* [[paper]](https://doi.org/10.1109/ICCV.1999.790410)
- **Surf: Speeded up robust features** — Bay, Tuytelaars, Van Gool, 2006. *ECCV.* [[paper]](https://doi.org/10.1007/11744023_32)
- **Machine learning for high-speed corner detection** — Rosten & Drummond, 2006. *ECCV.* [[paper]](https://doi.org/10.1007/11744023_34)
- **Brief: Binary robust independent elementary features** — Calonder, Lepetit, Strecha, Fua, 2010. *ECCV.* [[paper]](https://doi.org/10.1007/978-3-642-15561-1_56)
- **ORB: An efficient alternative to SIFT or SURF** — Rublee, Rabaud, Konolige, Bradski, 2011. *ICCV.* [[paper]](https://doi.org/10.1109/ICCV.2011.6126544)
- **BRISK: Binary robust invariant scalable keypoints** — Leutenegger, Chli, Siegwart, 2011. *ICCV.* [[paper]](https://doi.org/10.1109/ICCV.2011.6126542)
- **KAZE features** — Alcantarilla, Bartoli, Davison, 2012. *ECCV.* [[paper]](https://doi.org/10.1007/978-3-642-33783-3_16)
- **Fast Explicit Diffusion for Accelerated Features in Nonlinear Scale Spaces** — Alcantarilla, Nuevo, Bartoli, 2013. *BMVC.* [[paper]](https://doi.org/10.5244/C.27.13)
- **A performance evaluation of local descriptors** — Mikolajczyk & Schmid, 2005. *IEEE TPAMI.* [[paper]](https://doi.org/10.1109/TPAMI.2005.188)

#### Line / plane features

- **3D line mapping revisited** — Liu, Pautrat, Larsson, Pollefeys, 2023. *CVPR.* [[paper]](https://openaccess.thecvf.com/content/CVPR2023/html/Liu_3D_Line_Mapping_Revisited_CVPR_2023_paper.html) [[code]](https://github.com/cvg/limap)
- **Line-based structure from motion for urban environments** — Schindler, Krishnamurthy, Dellaert, 2006. *3DPVT.* [[paper]](https://doi.org/10.1109/3DPVT.2006.90)
- **LSD: A fast line segment detector with a false detection control** — Von Gioi, Jakubowicz, Morel, Randall, 2008. *IEEE TPAMI.* [[paper]](https://doi.org/10.1109/TPAMI.2008.300)
- **Structure-from-motion using lines: Representation, triangulation, and bundle adjustment** — Bartoli & Sturm, 2005. *CVIU.* [[paper]](https://doi.org/10.1016/j.cviu.2005.03.002)
- **Robust plane-based structure from motion** — Zhou, Jin, Ma, 2012. *CVPR.* [[paper]](https://doi.org/10.1109/CVPR.2012.6247837)
- **Locally planar patch features for real-time structure from motion** — Molton, Davison, Reid, 2004. *BMVC.* [[paper]](https://doi.org/10.5244/C.18.93)
- **Motion and structure from motion in a piecewise planar environment** — Faugeras & Lustman, 1988. *IJPRAI.* [[paper]](https://doi.org/10.1142/S0218001488000285)

#### Image pair selection

- **Scalable recognition with a vocabulary tree** — Nister & Stewenius, 2006. *CVPR.* [[paper]](https://doi.org/10.1109/CVPR.2006.264)
- **Object retrieval with large vocabularies and fast spatial matching** — Philbin, Chum, Isard, Sivic, Zisserman, 2007. *CVPR.* [[paper]](https://doi.org/10.1109/CVPR.2007.383172)
- **A vote-and-verify strategy for fast spatial verification in image retrieval** — Schönberger, Price, Sattler, Frahm, Pollefeys, 2017. *ACCV.* [[paper]](https://doi.org/10.1007/978-3-319-54181-5_21)
- **GraphMatch: Efficient large-scale graph construction for structure from motion** — Cui, Gao, Shen, Hu, Quan, 2017. *3DV.* [[paper]](https://doi.org/10.1109/3DV.2017.00029)
- **View-graph selection framework for SfM** — Shah, Srivastava, Narayanan, 2018. *ECCV.* [[paper]](https://doi.org/10.1007/978-3-030-01264-9_32)
- **Efficient SFM for large-scale UAV images based on graph-indexed BoW and parallel-constructed BA optimization** — Liu, Gao, Jiang, Jiang, 2022. *Remote Sensing.* [[paper]](https://doi.org/10.3390/rs14215619)
- **Graph-based consistent matching for structure-from-motion** — Shen, Zhu, Fang, Wang, Quan, 2016. *ECCV.* [[paper]](https://doi.org/10.1007/978-3-319-46487-9_9)
- **Large-scale image retrieval with attentive deep local features** — Noh, Araujo, Sim, Weyand, Han, 2017. *ICCV.* [[paper]](https://openaccess.thecvf.com/content_iccv_2017/html/Noh_Large-Scale_Image_Retrieval_ICCV_2017_paper.html) [[code]](https://github.com/tensorflow/models/tree/master/research/delf)

### 2.2 Camera Models and Calibration

- **Decentred lens-systems** — Conrady, 1919. *Monthly Notices of the Royal Astronomical Society.* [[paper]](https://doi.org/10.1093/mnras/79.5.384)
- **Decentering distortion of lenses** — Brown, 1966. *Photogrammetric Engineering.*
- **Close-range camera calibration** — Brown, 1971. *Photogrammetric Engineering.*
- **A rational algebraic formulation of the problem of relative orientation** — Thompson, 1959. *The Photogrammetric Record.* [[paper]](https://doi.org/10.1111/j.1477-9730.1959.tb01490.x)
- **Analytical self-calibration** — Kenefick, 1972. *Photogrammetric Engineering.*
- **The bundle adjustment — progress and prospect** — Brown, 1976. *XIII Congress of the ISPRS, Helsinki.*
- **Digital camera self-calibration** — Fraser, 1997. *ISPRS J.* [[paper]](https://doi.org/10.1016/S0924-2716(97)00005-1)
- **A flexible new technique for camera calibration** — Zhang, 2000. *IEEE TPAMI.* [[paper]](https://doi.org/10.1109/34.888718)

### 2.3 SfM Reconstruction and Bundle Adjustment

#### Fundamentals

- **Observations and least squares** — Mikhail & Ackermann, 1976.
- **Close-range photogrammetry and 3D imaging** — Luhmann, Robson, Kyle, Boehm, 2023. *Walter de Gruyter.* [[paper]](https://doi.org/10.1515/9783111029672)
- **A method for the solution of certain non-linear problems in least squares** — Levenberg, 1944. *Quart. Appl. Math.* [[paper]](https://doi.org/10.1090/qam/10666)
- **An algorithm for least-squares estimation of nonlinear parameters** — Marquardt, 1963. *SIAM J. Appl. Math.* [[paper]](https://doi.org/10.1137/0111030)
- **A testing procedure for use in geodetic networks** — Baarda, 1968. *Netherlands Geodetic Commission.*
- **ASPRS positional accuracy standards for digital geospatial data** — ASPRS, 2024. [[site]](https://www.asprs.org/a/society/divisions/pad/Accuracy/Positional_Accuracy_Standards.pdf)

#### Two-view geometry and minimal solvers

- **An efficient solution to the five-point relative pose problem** — Nistér, 2004. *IEEE TPAMI.* [[paper]](https://doi.org/10.1109/TPAMI.2004.17)
- **Random sample consensus: a paradigm for model fitting with applications to image analysis and automated cartography** — Fischler & Bolles, 1981. *CACM.* [[paper]](https://doi.org/10.1145/358669.358692)
- **Complete solution classification for the perspective-three-point problem** — Gao, Hou, Tang, Cheng, 2003. *IEEE TPAMI.* [[paper]](https://doi.org/10.1109/TPAMI.2003.1217599)
- **An analytic solution for the perspective 4-point problem** — Horaud, Conio, Leboulleux, Lacolle, 1989. *CVGIP.* [[paper]](https://doi.org/10.1016/0734-189X(89)90052-2)
- **EPnP: An accurate O(n) solution to the PnP problem** — Lepetit, Moreno-Noguer, Fua, 2009. *IJCV.* [[paper]](https://doi.org/10.1007/s11263-008-0152-6)
- **A robust O(n) solution to the perspective-n-point problem** — Li, Xu, Xie, 2012. *IEEE TPAMI.* [[paper]](https://doi.org/10.1109/TPAMI.2012.41)
- **Direct linear transformation from comparator coordinates into object space coordinates in close-range photogrammetry** — Abdel-Aziz & Karara, 1971. [[paper]](https://doi.org/10.14358/PERS.81.2.103) *(reprinted 2015, PE&RS.)*
- **Determining an initial image pair for fixing the scale of a 3D reconstruction from an image sequence** — Beder & Steffen, 2006. *DAGM.* [[paper]](https://doi.org/10.1007/11861898_66)

#### Incremental SfM

- **Structure-from-motion revisited** (COLMAP) — Schönberger & Frahm, 2016. *CVPR.* [[paper]](https://openaccess.thecvf.com/content_cvpr_2016/html/Schonberger_Structure-From-Motion_Revisited_CVPR_2016_paper.html) [[code]](https://github.com/colmap/colmap) [[site]](https://colmap.github.io/)
- **Towards linear-time incremental structure from motion** — Wu, 2013. *3DV.* [[paper]](https://doi.org/10.1109/3DV.2013.25)
- **Scene reconstruction and visualization from internet photo collections** — Snavely, 2008. *PhD thesis, University of Washington.*

#### Global SfM

- **Efficient and robust large-scale rotation averaging** — Chatterjee & Govindu, 2013. *ICCV.* [[paper]](https://doi.org/10.1109/ICCV.2013.70)
- **Robust rotation and translation estimation in multiview reconstruction** — Martinec & Pajdla, 2007. *CVPR.* [[paper]](https://doi.org/10.1109/CVPR.2007.383115)
- **Global fusion of relative motions for robust, accurate and scalable structure from motion** — Moulon, Monasse, Marlet, 2013. *ICCV.* [[paper]](https://doi.org/10.1109/ICCV.2013.403)
- **Robust global translations with 1DSfM** — Wilson & Snavely, 2014. *ECCV.* [[paper]](https://doi.org/10.1007/978-3-319-10578-9_5) [[project]](https://www.cs.cornell.edu/projects/1dsfm/)
- **Combining two-view constraints for motion estimation** — Govindu, 2001. *CVPR.* [[paper]](https://doi.org/10.1109/CVPR.2001.991019)
- **Global structure-from-motion by similarity averaging** — Cui, Gao, Shen, Hu, Quan, 2015. *ICCV.* [[paper]](https://doi.org/10.1109/ICCV.2015.105)
- **Global structure-from-motion revisited** (GLOMAP) — Pan, Baráth, Pollefeys, Schönberger, 2024. *ECCV.* [[arXiv]](https://arxiv.org/abs/2407.20219) [[code]](https://github.com/colmap/glomap)

#### Hierarchical SfM

- **Improving the efficiency of hierarchical structure-and-motion** — Gherardi, Farenzena, Fusiello, 2010. *CVPR.* [[paper]](https://doi.org/10.1109/CVPR.2010.5539782)
- **Structure-and-motion pipeline on a hierarchical cluster tree** — Farenzena, Fusiello, Gherardi, 2009. *ICCV Workshops.* [[paper]](https://doi.org/10.1109/ICCVW.2009.5457435)
- **Efficient structure from motion by graph optimization** — Havlena, Torii, Pajdla, 2010. *ECCV.* [[paper]](https://doi.org/10.1007/978-3-642-15552-9_8)

#### Solvers and downstream

- **Ceres solver: Tutorial & reference** — Agarwal, Mierle et al., 2012. [[code]](https://github.com/ceres-solver/ceres-solver) [[site]](http://ceres-solver.org/)
- **g²o: A general framework for graph optimization** — Kümmerle, Grisetti, Strasdat, Konolige, Burgard, 2011. *ICRA.* [[paper]](https://doi.org/10.1109/ICRA.2011.5979949) [[code]](https://github.com/RainerKuemmerle/g2o)
- **NeRF: Representing scenes as neural radiance fields for view synthesis** — Mildenhall, Srinivasan, Tancik, Barron, Ramamoorthi, Ng, 2021. *CACM.* [[paper]](https://doi.org/10.1145/3503250) [[project]](https://www.matthewtancik.com/nerf)
- **3D Gaussian Splatting for real-time radiance field rendering** — Kerbl, Kopanas, Leimkühler, Drettakis, 2023. *ACM TOG.* [[paper]](https://doi.org/10.1145/3592433) [[code]](https://github.com/graphdeco-inria/gaussian-splatting) [[project]](https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/)

### 2.4 Georeferencing

- **'Structure-from-Motion' photogrammetry: A low-cost, effective tool for geoscience applications** — Westoby, Brasington, Glasser, Hambrey, Reynolds, 2012. *Geomorphology.* [[paper]](https://doi.org/10.1016/j.geomorph.2012.08.021)
- **Optimising UAV topographic surveys processed with structure-from-motion: Ground control quality, quantity and bundle adjustment** — James, Robson, d'Oleire-Oltmanns, Niethammer, 2017. *Geomorphology.* [[paper]](https://doi.org/10.1016/j.geomorph.2016.11.021)
- **Evaluating the potential of post-processing kinematic (PPK) georeferencing for UAV-based structure-from-motion (SfM) photogrammetry and surface change detection** — Zhang et al., 2019. *Earth Surface Dynamics.* [[paper]](https://doi.org/10.5194/esurf-7-807-2019)
- **Accuracy assessment of real-time kinematics (RTK) measurements on unmanned aerial vehicles (UAV) for direct geo-referencing** — Ekaso, Nex, Kerle, 2020. *Geo-spatial Information Science.* [[paper]](https://doi.org/10.1080/10095020.2019.1710437)
- **Optimising UAV data acquisition and processing for photogrammetry: a review** — Pargieła, 2023. *Geomatics and Environmental Engineering.* [[paper]](https://doi.org/10.7494/geom.2023.17.3.29)
- **Optimization of ground control point (GCP) configuration for unmanned aerial vehicle (UAV) survey using structure from motion (SFM)** — Villanueva & Blanco, 2019. *ISPRS Archives.* [[paper]](https://doi.org/10.5194/isprs-archives-XLII-4-W12-167-2019)
- **Influences of the Ground Control Point (GCP) configuration on the UAV-derived Structure from Motion (SfM) in the coastal environment** — Luppichini, Paterni, Berton, Casarosa, Bini, 2025. *Earth Science Informatics.* [[paper]](https://doi.org/10.1007/s12145-024-01677-w)
- **Direct georeferencing with on-board navigation components of light weight UAV platforms** — Pfeifer, Glira, Briese, 2012. *ISPRS Archives.* [[paper]](https://doi.org/10.5194/isprsarchives-XXXIX-B1-487-2012)
- **Enhancing direct georeferencing using real-time kinematic UAVs and structure from motion-based photogrammetry for large-scale infrastructure** — Han & Han, 2024. *Drones.* [[paper]](https://doi.org/10.3390/drones8120736)
- **Accuracy assessment of post-processing kinematic georeferencing based on uncrewed aerial vehicle-based structures from motion multi-view stereo photogrammetry** — Hayamizu, 2024. *Geographical Research.* [[paper]](https://doi.org/10.1111/1745-5871.12624)
- **UAV photogrammetry accuracy assessment for corridor mapping based on the number and distribution of ground control points** — Ferrer-González, Agüera-Vega, Carvajal-Ramírez, Martínez-Carricondo, 2020. *Remote Sensing.* [[paper]](https://doi.org/10.3390/rs12152447)
- **UAV photogrammetry** — Eisenbeiß, 2009. *PhD thesis, ETH Zurich.* [[paper]](https://doi.org/10.3929/ethz-a-005939264)
- **Unmanned aerial systems for photogrammetry and remote sensing: A review** — Colomina & Molina, 2014. *ISPRS J.* [[paper]](https://doi.org/10.1016/j.isprsjprs.2014.02.013)

---

## 3. Deep Learning as Module-Level Replacements

### 3.1 DL Feature Detection and Matching

#### Learned detectors and descriptors

- **ImageNet classification with deep convolutional neural networks** — Krizhevsky, Sutskever, Hinton, 2012. *NeurIPS.* [[paper]](https://papers.nips.cc/paper_files/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html)
- **TILDE: A temporally invariant learned detector** — Verdie, Yi, Fua, Lepetit, 2015. *CVPR.* [[paper]](https://openaccess.thecvf.com/content_cvpr_2015/html/Verdie_TILDE_A_Temporally_2015_CVPR_paper.html)
- **Discriminative learning of deep convolutional feature point descriptors** — Simo-Serra, Trulls, Ferraz, Kokkinos, Fua, Moreno-Noguer, 2015. *ICCV.* [[paper]](https://openaccess.thecvf.com/content_iccv_2015/html/Simo-Serra_Discriminative_Learning_of_ICCV_2015_paper.html)
- **LIFT: Learned invariant feature transform** — Yi, Trulls, Lepetit, Fua, 2016. *ECCV.* [[paper]](https://doi.org/10.1007/978-3-319-46466-4_28) [[code]](https://github.com/cvlab-epfl/LIFT)
- **SuperPoint: Self-supervised interest point detection and description** — DeTone, Malisiewicz, Rabinovich, 2018. *CVPR-W.* [[paper]](https://openaccess.thecvf.com/content_cvpr_2018_workshops/w9/html/DeTone_SuperPoint_Self-Supervised_Interest_CVPR_2018_paper.html) [[code]](https://github.com/magicleap/SuperPointPretrainedNetwork)
- **LF-Net: Learning local features from images** — Ono, Trulls, Fua, Yi, 2018. *NeurIPS.* [[paper]](https://papers.nips.cc/paper_files/paper/2018/hash/f5496252609c43eb8a3d147ab9b9c006-Abstract.html) [[code]](https://github.com/vcg-uvic/lf-net-release)
- **D2-Net: A trainable CNN for joint description and detection of local features** — Dusmanu et al., 2019. *CVPR.* [[paper]](https://openaccess.thecvf.com/content_CVPR_2019/html/Dusmanu_D2-Net_A_Trainable_CNN_for_Joint_Description_and_Detection_of_CVPR_2019_paper.html) [[code]](https://github.com/mihaidusmanu/d2-net)
- **R2D2: Reliable and repeatable detector and descriptor** — Revaud, De Souza, Humenberger, Weinzaepfel, 2019. *NeurIPS.* [[paper]](https://papers.nips.cc/paper_files/paper/2019/hash/3198dfd0aef271d22f7bcddd6f12f5cb-Abstract.html) [[code]](https://github.com/naver/r2d2)
- **ASLFeat: Learning local features of accurate shape and localization** — Luo et al., 2020. *CVPR.* [[paper]](https://openaccess.thecvf.com/content_CVPR_2020/html/Luo_ASLFeat_Learning_Local_Features_of_Accurate_Shape_and_Localization_CVPR_2020_paper.html) [[code]](https://github.com/lzx551402/ASLFeat)
- **ALIKE: Accurate and lightweight keypoint detection and descriptor extraction** — Zhao, Wu, Chen, Jia, Ding, Lu, Wang, 2022. *IEEE TMM.* [[paper]](https://doi.org/10.1109/TMM.2022.3155927) [[code]](https://github.com/Shiaoming/ALIKE)
- **ALIKED: A lighter keypoint and descriptor extraction network via deformable transformation** — Zhao, Wu, Wang, Chen, Wang, Ma, 2023. *IEEE TIM.* [[paper]](https://doi.org/10.1109/TIM.2023.3271000) [[code]](https://github.com/Shiaoming/ALIKED)
- **DISK: Learning local features with policy gradient** — Tyszkiewicz, Fua, Trulls, 2020. *NeurIPS.* [[paper]](https://papers.nips.cc/paper/2020/hash/a42a596fc71e17828440030074d15e74-Abstract.html) [[code]](https://github.com/cvlab-epfl/disk)
- **XFeat: Accelerated features for lightweight image matching** — Potje, Cadar, Araujo, Martins, Nascimento, 2024. *CVPR.* [[paper]](https://openaccess.thecvf.com/content/CVPR2024/html/Potje_XFeat_Accelerated_Features_for_Lightweight_Image_Matching_CVPR_2024_paper.html) [[code]](https://github.com/verlab/accelerated_features)

#### Learned matchers

- **SuperGlue: Learning feature matching with graph neural networks** — Sarlin, DeTone, Malisiewicz, Rabinovich, 2020. *CVPR.* [[paper]](https://openaccess.thecvf.com/content_CVPR_2020/html/Sarlin_SuperGlue_Learning_Feature_Matching_With_Graph_Neural_Networks_CVPR_2020_paper.html) [[code]](https://github.com/magicleap/SuperGluePretrainedNetwork)
- **LightGlue: Local feature matching at light speed** — Lindenberger, Sarlin, Pollefeys, 2023. *ICCV.* [[paper]](https://openaccess.thecvf.com/content/ICCV2023/html/Lindenberger_LightGlue_Local_Feature_Matching_at_Light_Speed_ICCV_2023_paper.html) [[code]](https://github.com/cvg/LightGlue)
- **OmniGlue: Generalizable feature matching with foundation model guidance** — Jiang, Karpur, Cao, Iliopoulou, Araujo, 2024. *CVPR.* [[paper]](https://openaccess.thecvf.com/content/CVPR2024/html/Jiang_OmniGlue_Generalizable_Feature_Matching_with_Foundation_Model_Guidance_CVPR_2024_paper.html) [[code]](https://github.com/google-research/omniglue)

#### Detector-free matchers

- **Neighbourhood consensus networks** — Rocco, Cimpoi, Arandjelović, Torii, Pajdla, Sivic, 2018. *NeurIPS.* [[paper]](https://papers.nips.cc/paper_files/paper/2018/hash/8f7d807e1f53eff5f9efbe5cb81090fb-Abstract.html) [[code]](https://github.com/ignacio-rocco/ncnet)
- **Efficient neighbourhood consensus networks via submanifold sparse convolutions** — Rocco, Arandjelović, Sivic, 2020. *ECCV.* [[paper]](https://doi.org/10.1007/978-3-030-58545-7_35) [[code]](https://github.com/ignacio-rocco/sparse-ncnet)
- **Dual-resolution correspondence networks** — Li, Han, Rosa, Chen, Cai, Mikolajczyk, 2020. *NeurIPS.* [[paper]](https://papers.nips.cc/paper/2020/hash/c91591a8d461c2869b9f535ded3e213e-Abstract.html) [[code]](https://github.com/ActiveVisionLab/DualRC-Net)
- **LoFTR: Detector-free local feature matching with transformers** — Sun, Shen, Wang, Bao, Zhou, 2021. *CVPR.* [[paper]](https://openaccess.thecvf.com/content/CVPR2021/html/Sun_LoFTR_Detector-Free_Local_Feature_Matching_With_Transformers_CVPR_2021_paper.html) [[code]](https://github.com/zju3dv/LoFTR)
- **Quadtree attention for vision transformers** — Tang, Zhang, Liu, Yuille, 2022. *ICLR.* [[paper]](https://openreview.net/forum?id=fR-EnKWL_Zb) [[code]](https://github.com/Tangshitao/QuadtreeAttention)
- **ASpanFormer: Detector-free image matching with adaptive span transformer** — Chen et al., 2022. *ECCV.* [[paper]](https://doi.org/10.1007/978-3-031-19824-3_2) [[code]](https://github.com/apple/ml-aspanformer)
- **Efficient LoFTR: Semi-dense local feature matching with sparse-like speed** — Wang, He, Liu, Chen, Zhou, 2024. *CVPR.* [[paper]](https://openaccess.thecvf.com/content/CVPR2024/html/Wang_Efficient_LoFTR_Semi-Dense_Local_Feature_Matching_with_Sparse-Like_Speed_CVPR_2024_paper.html) [[code]](https://github.com/zju3dv/efficientloftr)
- **RDD: Robust feature detector and descriptor using deformable transformer** — Chen, Luo, Hu, Quan, Tan, 2025. *CVPR.* [[arXiv]](https://arxiv.org/abs/2505.08013)
- **RoMa: Robust dense feature matching** — Edstedt, Sun, Bökman, Wadenbäck, Felsberg, 2024. *CVPR.* [[paper]](https://openaccess.thecvf.com/content/CVPR2024/html/Edstedt_RoMa_Robust_Dense_Feature_Matching_CVPR_2024_paper.html) [[code]](https://github.com/Parskatt/RoMa)
- **Attention is all you need** — Vaswani et al., 2017. *NeurIPS.* [[paper]](https://papers.nips.cc/paper/2017/hash/3f5ee243547dee91fbd053c1c4a845aa-Abstract.html)

#### DL-based SfM with learned features

- **Detector-free structure from motion** — He, Pan, Shen, Li, Zhou, 2024. *CVPR.* [[paper]](https://openaccess.thecvf.com/content/CVPR2024/html/He_Detector-Free_Structure_from_Motion_CVPR_2024_paper.html) [[code]](https://github.com/zju3dv/DetectorFreeSfM)
- **Doppelgangers: Learning to disambiguate images of similar structures** — Cai, Lin, Xu, Li, Wang, Kanazawa, Snavely, 2023. *ICCV.* [[paper]](https://openaccess.thecvf.com/content/ICCV2023/html/Cai_Doppelgangers_Learning_to_Disambiguate_Images_of_Similar_Structures_ICCV_2023_paper.html) [[code]](https://github.com/RuojinCai/Doppelgangers)
- **Doppelgangers++: Improved visual disambiguation with geometric 3D features** — Xiangli, Chen, Li, Snavely, 2025. *CVPR.* [[arXiv]](https://arxiv.org/abs/2412.05826)
- **Image matching across wide baselines: From paper to practice** — Jin, Mishkin, Mishchuk, Matas, Fua, Yi, Trulls, 2021. *IJCV.* [[paper]](https://doi.org/10.1007/s11263-020-01385-0)

### 3.2 DL Pose Estimation

#### Absolute pose regression

- **PoseNet: A convolutional network for real-time 6-DoF camera relocalization** — Kendall, Grimes, Cipolla, 2015. *ICCV.* [[paper]](https://openaccess.thecvf.com/content_iccv_2015/html/Kendall_PoseNet_A_Convolutional_ICCV_2015_paper.html) [[code]](https://github.com/alexgkendall/caffe-posenet)
- **Modelling uncertainty in deep learning for camera relocalization** — Kendall & Cipolla, 2016. *ICRA.* [[paper]](https://doi.org/10.1109/ICRA.2016.7487679)
- **Image-based localization using LSTMs for structured feature correlation** — Walch, Hazirbas, Leal-Taixé, Sattler, Hilsenbeck, Cremers, 2017. *ICCV.* [[paper]](https://openaccess.thecvf.com/content_iccv_2017/html/Walch_Image-Based_Localization_Using_ICCV_2017_paper.html)
- **Geometry-aware learning of maps for camera localization** — Brahmbhatt, Gu, Kim, Hays, Kautz, 2018. *CVPR.* [[paper]](https://openaccess.thecvf.com/content_cvpr_2018/html/Brahmbhatt_Geometry-Aware_Learning_of_CVPR_2018_paper.html) [[code]](https://github.com/NVlabs/geomapnet)
- **Geometric loss functions for camera pose regression with deep learning** — Kendall & Cipolla, 2017. *CVPR.* [[paper]](https://openaccess.thecvf.com/content_cvpr_2017/html/Kendall_Geometric_Loss_Functions_CVPR_2017_paper.html)
- **Understanding the limitations of CNN-based absolute camera pose regression** — Sattler, Zhou, Pollefeys, Leal-Taixé, 2019. *CVPR.* [[paper]](https://openaccess.thecvf.com/content_CVPR_2019/html/Sattler_Understanding_the_Limitations_of_CNN-Based_Absolute_Camera_Pose_Regression_CVPR_2019_paper.html)

#### Relative pose regression

- **Relative camera pose estimation using convolutional neural networks** — Melekhov, Ylioinas, Kannala, Rahtu, 2017. *ACIVS.* [[paper]](https://doi.org/10.1007/978-3-319-70353-4_57)
- **RPNet: An end-to-end network for relative camera pose estimation** — En, Lechervy, Jurie, 2018. *ECCV Workshops.* [[paper]](https://doi.org/10.1007/978-3-030-11009-3_46)
- **RelPose: Predicting probabilistic relative rotation for single objects in the wild** — Zhang, Sun, Jampani, Jacobs, 2022. *ECCV.* [[paper]](https://doi.org/10.1007/978-3-031-19769-7_35) [[project]](https://jasonyzhang.com/relpose/)
- **RelPose++: Recovering 6D poses from sparse-view observations** — Lin, Jampani, Ramanan, Tulsiani, 2024. *3DV.* [[paper]](https://doi.org/10.1109/3DV62453.2024.00018) [[project]](https://amyxlase.github.io/relpose-plus-plus/)

#### Scene coordinate regression / learned SfM

- **Scene coordinate regression forests for camera relocalization in RGB-D images** — Shotton et al., 2013. *CVPR.* [[paper]](https://openaccess.thecvf.com/content_cvpr_2013/html/Shotton_Scene_Coordinate_Regression_2013_CVPR_paper.html)
- **Visual camera re-localization from RGB and RGB-D images using DSAC** — Brachmann & Rother, 2021. *IEEE TPAMI.* [[paper]](https://doi.org/10.1109/TPAMI.2021.3070754) [[code]](https://github.com/vislearn/dsacstar)
- **Accelerated coordinate encoding: Learning to relocalize in minutes using RGB and poses** — Brachmann, Cavallari, Prisacariu, 2023. *CVPR.* [[paper]](https://openaccess.thecvf.com/content/CVPR2023/html/Brachmann_Accelerated_Coordinate_Encoding_Learning_To_Relocalize_in_Minutes_Using_RGB_CVPR_2023_paper.html) [[code]](https://github.com/nianticlabs/ace)

#### Correspondence classifiers

- **Learning two-view correspondences and geometry using order-aware network** — Zhang et al., 2019. *ICCV.* [[paper]](https://openaccess.thecvf.com/content_ICCV_2019/html/Zhang_Learning_Two-View_Correspondences_and_Geometry_Using_Order-Aware_Network_ICCV_2019_paper.html) [[code]](https://github.com/zjhthu/OANet)
- **Progressive correspondence pruning by consensus learning** — Zhao, Ge, Cai, Xu, Zhou, Wang, Wang, 2021. *ICCV.* [[paper]](https://openaccess.thecvf.com/content/ICCV2021/html/Zhao_Progressive_Correspondence_Pruning_by_Consensus_Learning_ICCV_2021_paper.html) [[code]](https://github.com/sailor-z/CLNet)

### 3.3 Hybrid SfM with Learned Priors

- **Pixel-perfect structure-from-motion with featuremetric refinement** — Lindenberger, Sarlin, Larsson, Pollefeys, 2021. *ICCV.* [[paper]](https://openaccess.thecvf.com/content/ICCV2021/html/Lindenberger_Pixel-Perfect_Structure-From-Motion_With_Featuremetric_Refinement_ICCV_2021_paper.html) [[code]](https://github.com/cvg/pixel-perfect-sfm)
- **MP-SfM: Monocular surface priors for robust structure-from-motion** — Pataki, Sarlin, Pollefeys, Larsson, 2025. *CVPR.* [[arXiv]](https://arxiv.org/abs/2504.20040) [[code]](https://github.com/cvg/mpsfm)
- **Depth Anything: Unleashing the power of large-scale unlabeled data** — Yang et al., 2024. *CVPR.* [[paper]](https://openaccess.thecvf.com/content/CVPR2024/html/Yang_Depth_Anything_Unleashing_the_Power_of_Large-Scale_Unlabeled_Data_CVPR_2024_paper.html) [[code]](https://github.com/LiheYoung/Depth-Anything)
- **Depth Anything V2** — Yang et al., 2024. *NeurIPS.* [[paper]](https://papers.nips.cc/paper_files/paper/2024/hash/26cfdcd8fe6fd75fc53e92963a05c722-Abstract-Conference.html) [[code]](https://github.com/DepthAnything/Depth-Anything-V2)
- **Metric3D v2: A versatile monocular geometric foundation model for zero-shot metric depth and surface normal estimation** — Hu et al., 2024. *IEEE TPAMI.* [[paper]](https://doi.org/10.1109/TPAMI.2024.3444912) [[code]](https://github.com/YvanYin/Metric3D)
- **DINOv2: Learning robust visual features without supervision** — Oquab et al., 2023. [[arXiv]](https://arxiv.org/abs/2304.07193) [[code]](https://github.com/facebookresearch/dinov2)

---

## 4. End-to-End and Feed-Forward SfM

### 4.1 End-to-End Differentiable SfM

- **DeepSFM: Structure from motion via deep bundle adjustment** — Wei, Liu, Wang, Liu, 2020. *ECCV.* [[paper]](https://doi.org/10.1007/978-3-030-58452-8_14) [[code]](https://github.com/weixk2015/DeepSFM)
- **VGGSfM: Visual geometry grounded deep structure from motion** — Wang, Karaev, Rupprecht, Novotny, 2024. *CVPR.* [[paper]](https://openaccess.thecvf.com/content/CVPR2024/html/Wang_VGGSfM_Visual_Geometry_Grounded_Deep_Structure_From_Motion_CVPR_2024_paper.html) [[code]](https://github.com/facebookresearch/vggsfm)
- **FlowMap: High-quality camera poses, intrinsics, and depth via gradient descent** — Smith et al., 2025. *3DV.* [[arXiv]](https://arxiv.org/abs/2404.15259) [[code]](https://github.com/dcharatan/flowmap) [[project]](https://cameronosmith.github.io/flowmap/)
- **Scene coordinate reconstruction: Posing of image collections via incremental learning of a relocalizer** (ACE0) — Brachmann et al., 2024. *ECCV.* [[arXiv]](https://arxiv.org/abs/2404.14351) [[code]](https://github.com/nianticlabs/acezero) [[project]](https://nianticlabs.github.io/acezero/)
- **PoseDiffusion: Solving pose estimation via diffusion-aided bundle adjustment** — Wang et al., 2023. *ICCV.* [[paper]](https://openaccess.thecvf.com/content/ICCV2023/html/Wang_PoseDiffusion_Solving_Pose_Estimation_via_Diffusion-Aided_Bundle_Adjustment_ICCV_2023_paper.html) [[code]](https://github.com/facebookresearch/PoseDiffusion)

### 4.2 DUSt3R Family

#### Core pairwise pointmap regression

- **DUSt3R: Geometric 3D vision made easy** — Wang, Leroy, Cabon, Chidlovskii, Revaud, 2024. *CVPR.* [[paper]](https://openaccess.thecvf.com/content/CVPR2024/html/Wang_DUSt3R_Geometric_3D_Vision_Made_Easy_CVPR_2024_paper.html) [[code]](https://github.com/naver/dust3r)
- **Grounding image matching in 3D with MASt3R** — Leroy, Cabon, Revaud, 2024. *ECCV.* [[paper]](https://doi.org/10.1007/978-3-031-72664-4_5) [[code]](https://github.com/naver/mast3r)

#### Scalable SfM on top of MASt3R

- **MASt3R-SfM: A fully-integrated solution for unconstrained structure-from-motion** — Duisterhof, Zust, Weinzaepfel, Leroy, Cabon, Revaud, 2025. *3DV.* [[arXiv]](https://arxiv.org/abs/2409.19152) [[code]](https://github.com/naver/mast3r)
- **Light3R-SfM: Towards feed-forward structure-from-motion** — Elflein, Agostinho, Leal-Taixé, 2025. *CVPR.* [[arXiv]](https://arxiv.org/abs/2501.14914) [[project]](https://selflein.github.io/Light3R/)

#### Memory-based and incremental variants

- **3D reconstruction with spatial memory** (Spann3R) — Wang & Agapito, 2025. *3DV.* [[arXiv]](https://arxiv.org/abs/2408.16061) [[code]](https://github.com/HengyiWang/spann3r) [[project]](https://hengyiwang.github.io/projects/spanner)
- **MUSt3R: Multi-view network for stereo 3D reconstruction** — Cabon, Stoffl, Leroy, Revaud, 2025. *CVPR.* [[arXiv]](https://arxiv.org/abs/2503.01661) [[code]](https://github.com/naver/must3r)
- **Continuous 3D perception model with persistent state** (CUT3R) — Wang, Zhang, Holynski, Efros, Kanazawa, 2025. *CVPR.* [[arXiv]](https://arxiv.org/abs/2501.12387) [[code]](https://github.com/CUT3R/CUT3R) [[project]](https://cut3r.github.io/)
- **Fast3R: Towards 3D reconstruction of 1000+ images in one forward pass** — Yang et al., 2025. *CVPR.* [[arXiv]](https://arxiv.org/abs/2501.13928) [[code]](https://github.com/facebookresearch/fast3r) [[project]](https://fast3r-3d.github.io/)

#### Auxiliary-input and pose-conditioned variants

- **Pow3R: Empowering unconstrained 3D reconstruction with camera and scene priors** — Jang, Weinzaepfel, Leroy, Agapito, Revaud, 2025. *CVPR.* [[arXiv]](https://arxiv.org/abs/2503.17316)

### 4.3 VGGT Family and Related

#### Core parallel transformer

- **VGGT: Visual Geometry Grounded Transformer** — Wang, Chen, Karaev, Vedaldi, Rupprecht, Novotny, 2025. *CVPR.* [[arXiv]](https://arxiv.org/abs/2503.11651) [[code]](https://github.com/facebookresearch/vggt)

#### Acceleration and scaling

- **VGG-T³: Offline feed-forward 3D reconstruction at scale** — Elflein et al., 2026. [[arXiv]](https://arxiv.org/abs/2602.23361) [[project]](https://research.nvidia.com/labs/dvl/projects/vgg-ttt/)
- **FastVGGT: Training-free acceleration of visual geometry transformer** — Shen et al., 2025. [[arXiv]](https://arxiv.org/abs/2509.02560) [[code]](https://github.com/mystorm16/FastVGGT)
- **Faster VGGT with block-sparse global attention** — Schmidt et al., 2025. [[arXiv]](https://arxiv.org/abs/2509.07120)
- **VGGT-Long: Chunk it, Loop it, Align it — Pushing VGGT's Limits on Kilometer-scale Long RGB Sequences** — Deng, Ti, Xu, Yang, Xie, 2025. [[arXiv]](https://arxiv.org/abs/2507.16443) [[code]](https://github.com/DengKaiCQ/VGGT-Long)

#### Permutation-equivariant and factored variants

- **π³: Scalable Permutation-Equivariant Visual Geometry Learning** — Wang et al., 2025. *ICLR 2026.* [[arXiv]](https://arxiv.org/abs/2507.13347) [[code]](https://github.com/yyfz/Pi3)
- **MapAnything: Universal Feed-Forward Metric 3D Reconstruction** — Keetha et al., 2026. *3DV.* [[arXiv]](https://arxiv.org/abs/2509.13414) [[code]](https://github.com/facebookresearch/map-anything) [[project]](https://map-anything.github.io/)
- **AMB3R: Accurate Feed-forward Metric-scale 3D Reconstruction with Backend** — Wang & Agapito, 2025. [[arXiv]](https://arxiv.org/abs/2511.20343) [[project]](https://hengyiwang.github.io/projects/amber)

### 4.4 Dynamic and SLAM Variants

- **MonST3R: A simple approach for estimating geometry in the presence of motion** — Zhang et al., 2024. [[arXiv]](https://arxiv.org/abs/2410.03825) [[code]](https://github.com/Junyi42/monst3r) [[project]](https://monst3r-project.github.io/)
- **MV-DUSt3R+: Single-stage scene reconstruction from sparse views in 2 seconds** — Tang et al., 2025. *CVPR.* [[arXiv]](https://arxiv.org/abs/2412.06974) [[code]](https://github.com/facebookresearch/mvdust3r) [[project]](https://mv-dust3rp.github.io/)
- **MASt3R-SLAM: Real-time dense SLAM with 3D reconstruction priors** — Murai, Dexheimer, Davison, 2025. *CVPR.* [[arXiv]](https://arxiv.org/abs/2412.12392) [[code]](https://github.com/rmurai0610/MASt3R-SLAM) [[project]](https://edexheim.github.io/mast3r-slam/)
- **SLAM3R: Real-time dense scene reconstruction from monocular RGB videos** — Liu et al., 2025. *CVPR.* [[arXiv]](https://arxiv.org/abs/2412.09401) [[code]](https://github.com/PKU-VCL-3DV/SLAM3R)

---

## 5. Benchmark Datasets

### 5.1 Photogrammetric Benchmarks

- **UseGeo — A UAV-based multi-sensor dataset for geospatial research** — Nex et al., 2024. *ISPRS Open J.* [[paper]](https://doi.org/10.1016/j.ophoto.2024.100070) [[site]](https://usergeo.eu/)
- **ISPRS benchmark for multi-platform photogrammetry** — Nex, Gerke, Remondino, Przybilla, Bäumker, Zurhorst, 2015. *ISPRS Annals.* [[paper]](https://doi.org/10.5194/isprsannals-II-3-W4-135-2015)
- **Benchmarking high density image matching for oblique airborne imagery** — Cavegn, Haala, Nebiker, Rothermel, Tutzauer, 2014. *ISPRS Archives.* [[paper]](https://doi.org/10.5194/isprsarchives-XL-3-45-2014)
- **The ISPRS benchmark on urban object classification and 3D building reconstruction** — Rottensteiner et al., 2012. *ISPRS Annals.* [[paper]](https://doi.org/10.5194/isprsannals-I-3-293-2012) [[site]](https://www.isprs.org/resources/datasets/benchmarks/UrbanSemLab/default.aspx)
- **DublinCity: Annotated LiDAR point cloud and its applications** — Zolanvari et al., 2019. *BMVC.* [[arXiv]](https://arxiv.org/abs/1909.03613) [[site]](https://v-sense.scss.tcd.ie/DublinCity/)
- **2015 aerial laser and photogrammetry survey of Dublin city collection record** — Laefer et al., 2017. [[site]](https://geo.nyu.edu/catalog/nyu-2451-38684)
- **The Hessigheim 3D (H3D) benchmark on semantic segmentation of high-resolution 3D point clouds and textured meshes from UAV LiDAR and Multi-View-Stereo** — Kölle et al., 2021. *ISPRS Open J.* [[paper]](https://doi.org/10.1016/j.ophoto.2021.100001) [[site]](https://ifpwww.ifp.uni-stuttgart.de/benchmark/hessigheim/default.aspx)
- **GauU-scene: A scene reconstruction benchmark on large scale 3D reconstruction dataset using Gaussian splatting** — Xiong, Li, Li, 2024. [[arXiv]](https://arxiv.org/abs/2401.14032) [[code]](https://github.com/GauU-Scene/Gauu-Scene-Dataset)
- **UAVScenes: A multi-modal dataset for UAVs** — Wang et al., 2025. *ICCV.* [[arXiv]](https://arxiv.org/abs/2507.22412) [[code]](https://github.com/sijieaaa/UAVScenes)
- **Depth estimation and 3D reconstruction from UAV-borne imagery: Evaluation on the UseGeo dataset** — Hermann et al., 2024. *ISPRS Open J.* [[paper]](https://doi.org/10.1016/j.ophoto.2024.100065)
- **Benchmarking the extraction of 3D geometry from UAV images with deep learning methods** — Nex et al., 2023. *ISPRS Archives.* [[paper]](https://doi.org/10.5194/isprs-archives-XLVIII-1-W3-2023-123-2023)
- **AerialMegaDepth: Learning aerial-ground reconstruction and view synthesis** — Vuong, Khatri, Qin, Kanazawa, 2025. *CVPR.* [[arXiv]](https://arxiv.org/abs/2504.13157) [[code]](https://github.com/kvuong2711/aerial-megadepth) [[project]](https://aerial-megadepth.github.io/)

### 5.2 Computer Vision Benchmarks

- **Common objects in 3D: Large-scale learning and evaluation of real-life 3D category reconstruction** (CO3D) — Reizenstein, Shapovalov, Henzler, Sbordone, Labatut, Novotny, 2021. *ICCV.* [[paper]](https://openaccess.thecvf.com/content/ICCV2021/html/Reizenstein_Common_Objects_in_3D_Large-Scale_Learning_and_Evaluation_of_Real-Life_ICCV_2021_paper.html) [[code]](https://github.com/facebookresearch/co3d)
- **ScanNet: Richly-annotated 3D reconstructions of indoor scenes** — Dai et al., 2017. *CVPR.* [[paper]](https://openaccess.thecvf.com/content_cvpr_2017/html/Dai_ScanNet_Richly-Annotated_3D_CVPR_2017_paper.html) [[site]](http://www.scan-net.org/)
- **ScanNet++: A high-fidelity dataset of 3D indoor scenes** — Yeshwanth, Liu, Nießner, Dai, 2023. *ICCV.* [[paper]](https://openaccess.thecvf.com/content/ICCV2023/html/Yeshwanth_ScanNet_A_High-Fidelity_Dataset_of_3D_Indoor_Scenes_ICCV_2023_paper.html) [[site]](https://kaldir.vc.in.tum.de/scannetpp/)
- **MegaDepth: Learning single-view depth prediction from internet photos** — Li & Snavely, 2018. *CVPR.* [[paper]](https://openaccess.thecvf.com/content_cvpr_2018/html/Li_MegaDepth_Learning_Single-View_CVPR_2018_paper.html) [[site]](https://www.cs.cornell.edu/projects/megadepth/)
- **A multi-view stereo benchmark with high-resolution images and multi-camera videos** (ETH3D) — Schöps et al., 2017. *CVPR.* [[paper]](https://openaccess.thecvf.com/content_cvpr_2017/html/Schops_A_Multi-View_Stereo_CVPR_2017_paper.html) [[site]](https://www.eth3d.net/)
- **Tanks and Temples: Benchmarking large-scale scene reconstruction** — Knapitsch, Park, Zhou, Koltun, 2017. *ACM TOG.* [[paper]](https://doi.org/10.1145/3072959.3073599) [[site]](https://www.tanksandtemples.org/)
- **Large scale multi-view stereopsis evaluation** (DTU) — Jensen et al., 2014. *CVPR.* [[paper]](https://openaccess.thecvf.com/content_cvpr_2014/html/Jensen_Large_Scale_Multi-view_2014_CVPR_paper.html) [[site]](https://roboimagedata.compute.dtu.dk/)
- **Large-scale data for multiple-view stereopsis** (DTU extended) — Aanæs et al., 2016. *IJCV.* [[paper]](https://doi.org/10.1007/s11263-016-0902-9)
- **Map-free visual relocalization: Metric pose relative to a single image** — Arnold et al., 2022. *ECCV.* [[paper]](https://doi.org/10.1007/978-3-031-20047-2_40) [[code]](https://github.com/nianticlabs/map-free-reloc) [[site]](https://research.nianticlabs.com/mapfree-reloc-benchmark)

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

- **Structure-from-motion revisited** — Schönberger & Frahm, 2016. *CVPR.* [[paper]](https://openaccess.thecvf.com/content_cvpr_2016/html/Schonberger_Structure-From-Motion_Revisited_CVPR_2016_paper.html) [[code]](https://github.com/colmap/colmap)
- **OpenMVG: Open Multiple View Geometry** — Moulon, Monasse, Perrot, Marlet, 2017. *RRPR.* [[paper]](https://doi.org/10.1007/978-3-319-56414-2_5) [[code]](https://github.com/openMVG/openMVG)
- **AliceVision Meshroom: An open-source 3D reconstruction pipeline** — Griwodz et al., 2021. *ACM MMSys.* [[paper]](https://doi.org/10.1145/3458305.3478443) [[code]](https://github.com/alicevision/Meshroom)
- **MicMac — a free, open-source solution for photogrammetry** — Rupnik, Daakir, Pierrot-Deseilligny, 2017. *Open Geospatial Data, Software and Standards.* [[paper]](https://doi.org/10.1186/s40965-017-0027-2) [[code]](https://github.com/micmacIGN/micmac)
- **ODM — A command line toolkit to generate maps, point clouds, 3D models and DEMs from drone, balloon or kite images** — OpenDroneMap Authors, 2020. [[code]](https://github.com/OpenDroneMap/ODM)
- **OpenSfM — An open source Structure from Motion library** — Mapillary, 2014. [[code]](https://github.com/mapillary/OpenSfM)
- **Agisoft Metashape user manual: Professional edition** — Agisoft, 2019. [[site]](https://www.agisoft.com/)
- **Pix4D: Photogrammetry software for drone mapping** — Pix4D SA. [[site]](https://www.pix4d.com/)
- **DJI Terra** — DJI Enterprise. [[site]](https://enterprise.dji.com/dji-terra)

---

## 7. Evaluation on Photogrammetric Data

Recent studies evaluating DL / feed-forward SfM against photogrammetric standards:

- **An evaluation of DUSt3R/MASt3R/VGGT 3D reconstruction on photogrammetric aerial blocks** — Wu et al., 2025. *Geo-spatial Information Science.* [[paper]](https://doi.org/10.1080/10095020.2025.2516879)
- **Analysis of LightGlue matching for robust TIN-based UAV image mosaicking** — Kim, Ban, Kim, Kim, 2025. *Remote Sensing.* [[paper]](https://doi.org/10.3390/rs17223767)
- **AerialMegaDepth: Learning aerial-ground reconstruction and view synthesis** — Vuong et al., 2025. *CVPR.* [[arXiv]](https://arxiv.org/abs/2504.13157) [[code]](https://github.com/kvuong2711/aerial-megadepth)
- **Benchmarking the extraction of 3D geometry from UAV images with deep learning methods** — Nex et al., 2023. *ISPRS Archives.* [[paper]](https://doi.org/10.5194/isprs-archives-XLVIII-1-W3-2023-123-2023)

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

Missing a paper, a broken link, or a wrong DOI? Open an issue or pull request.

## License

This list is released under a Creative Commons Attribution 4.0 (CC-BY-4.0) license. Papers and software linked herein are the property of their respective authors.
