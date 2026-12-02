# Anomaly detection

Anomaly detection (AD) looks for departures of the data from the expected background without committing in advance to a single signal model. In HEP, this can be used to complement our traditional search strategies for new physics. By scanning the phase space for interesting regions with an anomaly detector instead of conducting a search for one particular model, we can cover a much broader range of possible signals than a dedicated search, at the price of some sensitivity to any single signal compared with a search designed for it. The same toolbox is also used for two different problems: detector and data-quality monitoring, where the anomaly is a malfunction rather than new physics, and validation of generative models.

In the literature and below, different anomaly detection methods are classified according to the strength of their physics assumptions. We refer to this as their degree of supervision, which does not always match the degree of supervision of the ML architecture. On one end of the spectrum, unsupervised methods assume no physics information and rely on the assumption that new physics is likely to be an outlier in the given feature space. On the other end of the spectrum, semi-supervised methods use simulation to place specific priors on the signal. Between these two extremes lies weak supervision, which uses information on the physics signature to design the anomaly search, for example by assuming the signal to be highly localized in a resonance search. Along this spectrum, methods trade breadth for power: the more a method assumes about the signal, the more powerful it is for signals that fit those assumptions, and the fewer signals it covers. The list below is organised by the assumption each method makes about the signal and the statistical structure it relies on: a localised resonance with sidebands, an outlier in feature space, a deviation from a reference sample, or a set of candidate signal models.

An anomaly detector can only find what is visible in the features it is given, so the choice of input representation matters as much as the choice of algorithm (see Input features and representations).

*There is an [anomaly detection task force](https://lhc-bsm-wg.docs.cern.ch/taskforce/#anomaly-detection-task-force) in the BSM working group with an [e-group](https://groups-portal.web.cern.ch/group/lhc-bsm-ad-taskforce/details) and a [Mattermost channel](https://mattermost.web.cern.ch/lhc-bsm-wg/channels/lhc-anomaly-detection-task-force) on the [LHC BSM WG Mattermost](https://mattermost.web.cern.ch/signup_user_complete/?id=xpa7nbbg6trtbyrdz16uf77tqe) (Join the LHC BSM WG Mattermost first, then join the channel).* 

## Recommended starting points


- **Machine Learning for Anomaly Detection in Particle Physics**, Belis et al. (2023) ([arXiv:2312.14190](https://arxiv.org/abs/2312.14190)) — *the standard review of the area; read this first*
- **Model-Agnostic Signal Discovery with Machine Learning: Bridging the Gap Between Theory and Practice**, Amram et al. (2026) ([arXiv:2605.31103](https://arxiv.org/abs/2605.31103)) — *very recent review, read this for the most up-to-date summary on developments*
- **Anomaly Detection for Physics Analysis and Less than Supervised Learning**, Nachman (2020) ([arXiv:2010.14554](https://arxiv.org/abs/2010.14554)) — *short and conceptual; explains the supervision spectrum and why weak supervision helps*
- **Data Quality Monitoring Anomaly Detection** Pol et al. (2022) ([eprint](https://www.worldscientific.com/doi/pdf/10.1142/9789811234033_0005)) — *Artificial Intelligence for High Energy Physics, Chapter 5, explores how machine learning (ML) methods of anomaly detection can help improve the existing DQM pipeline*


## Curated paper list


### Resonant anomaly detection

- **Classification without labels: Learning from mixed samples in high energy physics**, Metodiev et al. (2017) ([arXiv:1708.02949](https://arxiv.org/abs/1708.02949)) — *introduction of the CWoLa principle that a classification between two mixed label datasets is theoretically as powerful as a supervised classification; not yet anomaly detection or resonant*
- **Anomaly Detection for Resonant New Physics with Machine Learning**, Collins et al. (2018) ([arXiv:1805.02664](https://arxiv.org/abs/1805.02664)) — *first application of CWoLa principle to resonant anomaly detection, relies on input features being decorrelated from resonant mass, PRD follow-up in ([arXiv:1902.02634](https://arxiv.org/abs/1902.02634))*
- **Anomaly Detection with Density Estimation**, Nachman and Shih (2020) ([arXiv:2001.04990](https://arxiv.org/abs/2001.04990)) — *ANODE learns the background density in the sidebands, interpolates it into the signal region, and uses the ratio of data to background density as the anomaly score*
- **In-situ background templates for weakly supervised classifiers**: SALAD, Andreassen et al. (2020) ([arXiv:2001.05001](https://arxiv.org/abs/2001.05001)); CATHODE, Hallin et al. (2021) ([arXiv:2109.00546](https://arxiv.org/abs/2109.00546)); CURTAINs, Raine et al. (2022) ([arXiv:2203.09470](https://arxiv.org/abs/2203.09470)); FETA, Golling et al. (2022) ([arXiv:2212.11285](https://arxiv.org/abs/2212.11285)) — *related methods that build a background template in the signal region, from sideband data (CATHODE, CURTAINs) or from simulation corrected in the sidebands (SALAD, FETA), and train a classifier against the data to select signal-like events; unlike CWoLa hunting, they can handle features correlated with the resonant mass*
- **Removing background sculpting:** LaCATHODE, Hallin et al. (2022) ([arXiv:2210.14924](https://arxiv.org/abs/2210.14924)); conditional-flow decorrelation, Klein and Golling (2022) ([arXiv:2211.02486](https://arxiv.org/abs/2211.02486)); domain adaptation decorrelation, Benne et al. ([arXiv:2609.17659](https://arxiv.org/abs/2609.17659)) — *even slight correlations between anomaly detector features and the resonant feature can sculpt the invariant mass spectrum and hinder fit-based background estimation; listed papers address this in various ways*


### Outlier detection

- **Searching for New Physics with Deep Autoencoders**, Farina, Nakai, and Shih (2018) ([arXiv:1808.08992](https://arxiv.org/abs/1808.08992)), and **QCD or What?**, Heimel et al. (2018) ([arXiv:1808.08979](https://arxiv.org/abs/1808.08979)) — *two simultaneous papers introducing autoencoders for new physics searches; train on QCD jets and use reconstruction error as an anomaly score*
- **Autoencoders for Unsupervised Anomaly Detection in High Energy Physics**, Finke et al. (2021) ([arXiv:2104.09051](https://arxiv.org/abs/2104.09051)) — *investigation of AE limitations; shows that AEs have a complexity bias and are therefore not sensitive to anomalies less complex than the background data*
- **A Normalized Autoencoder for LHC Triggers**, Dillon et al. (2022) ([arXiv:2206.14225](https://arxiv.org/abs/2206.14225)) — *autoencoder models which place restrictions on the form of the latent space (such as the normalized AEs used here) have a significantly reduced complexity bias*
- **Wasserstein normalized autoencoder for anomaly detection**, CMS Collaboration (2025) ([arXiv:2510.02168](https://arxiv.org/abs/2510.02168)) — *normalized autoencoder trained by minimising a Wasserstein distance to the training data, which makes training stable, gives a signal-agnostic stopping criterion, and directly tackles outlier reconstruction*
- **Unsupervised clustering for collider physics**, Mikuni and Canelli (2020) ([arXiv:2010.07106](https://arxiv.org/abs/2010.07106)) — *example of clustering-based AD, which clusters similar events together to obtain a "new physics cluster", typically used together with dimension-reducing embeddings*
- **Autoencoders on field-programmable gate arrays for real-time, unsupervised new physics detection at 40 MHz at the Large Hadron Collider**, Govorkova et al. (2021) ([arXiv:2108.03986](https://arxiv.org/abs/2108.03986)) — *autoencoders compressed to run on FPGAs within the latency and resource limits of a hardware trigger, showing that outlier detection can select events in real time at the full collision rate*


### Statistical tests against a reference

- **Learning New Physics from a Machine**, D'Agnolo and Wulzer (2018) ([arXiv:1806.02350](https://arxiv.org/abs/1806.02350)) — *first proposal of NPLM: a neural network approximates the log-likelihood ratio between data and a Standard Model reference sample, and the trained loss serves directly as the test statistic, giving a p-value without any signal hypothesis*
- **Learning Multivariate New Physics**, D'Agnolo et al. (2019) ([arXiv:1912.12155](https://arxiv.org/abs/1912.12155)) — *NPLM on realistic multivariate final states, with a study of its sensitivity to different benchmark signals*
- **Model-independent detection of new physics signals using interpretable semi-supervised classifier tests**, Chakravati et al. (2021) ([arXiv:2102.07679](https://arxiv.org/abs/2102.07679)) — *a classifier trained to separate background simulation from the data is turned into a two-sample test (estimated likelihood ratio, AUC or misclassification error) with no signal assumption; also estimates the signal strength and uses active subspaces to interpret what was detected*
- **Learning New Physics from an Imperfect Machine**, D'Agnolo et al. (2021) ([arXiv:2111.13633](https://arxiv.org/abs/2111.13633)) — *systematic uncertainties in the reference model included via nuisance parameters, a prerequisite for using NPLM on real data*

### Signal-informed (semi-supervised) anomaly detection

- **Quasi Anomalous Knowledge**, Park et al. (2020) ([arXiv:2011.03550](https://arxiv.org/abs/2011.03550)) — *QUAK uses simulations of multiple possible signal models to construct a score sensitive to a range of different signals*
- **Anomaly Awareness**, Khosa and Sanz (2020) ([arXiv:2007.14462](https://arxiv.org/abs/2007.14462)) — *a classifier trained on background is also exposed to a range of simulated anomalies through a modified loss, so that it generalises better to anomalies it was never shown; the same idea as Outlier Exposure, used for jets with VAEs in [arXiv:2007.01850](https://arxiv.org/abs/2007.01850), with a VAE-based follow-up in [arXiv:2504.11520](https://arxiv.org/abs/2504.11520)*


### Input features and representations for AD

- **Anomaly Detection under Coordinate Transformations**, Kasieczka et al. (2022) ([arXiv:2209.06225](https://arxiv.org/abs/2209.06225)) — *what counts as "rare" depends on the choice of coordinates: autoencoder and flow-based scores can fail after a change of input variables, while weakly supervised likelihood ratios are unaffected; the conceptual reason feature choice matters, especially for unsupervised methods*
- **Back to the Roots: Tree-based Algorithms for Weakly Supervised Anomaly Detection**, Finke et al. (2023) ([arXiv:2309.13111](https://arxiv.org/abs/2309.13111)) — *BDTs improve robustness to uninformative features for weakly supervised AD, allowing for the use of larger high-level feature sets and improving how broadly sensitive a weakly supervised search can be*
- **Solving Key Challenges in Collider Physics with Foundation Models**, Mikuni and Nachman (2024) ([arXiv:2404.16091](https://arxiv.org/abs/2404.16091)) — *while training from scratch on low-level features for weakly supervised AD typically costs sensitivity, pre-training the model can limit the loss, making the search more model-agnostic*
- **Anomaly preserving contrastive neural embeddings for end-to-end model-independent searches at the LHC**, Metzger et al. (2025) ([arXiv:2502.15926](https://arxiv.org/abs/2502.15926)) — *contrastive embeddings trained on background simulation compress inclusive events to a few dimensions, and an [NPLM](https://arxiv.org/pdf/2204.02317) test runs on top without any signal assumption*


### Anomaly detection searches

- **Dijet Resonance Search with Weak Supervision using $\sqrt{s}$ = 13 TeV pp Collisions in the ATLAS Detector**, ATLAS Collaboration (2020) ([arXiv:2005.02983](https://arxiv.org/abs/2005.02983)) — *first experimental application of weakly supervised AD at the LHC using [CWoLa Hunting](https://arxiv.org/abs/1902.02634) in a dijet A$\rightarrow$BC resonance search over the full Run 2 dataset*
- **Weakly Supervised Anomaly Detection for Resonant New Physics in the Dijet Final State with the ATLAS Detector**, ATLAS Collaboration (2025) ([arXiv:2502.09770](https://arxiv.org/abs/2502.09770)) — *second ATLAS weakly supervised dijet search in Run 2 data using [SALAD](https://arxiv.org/abs/2001.05001) and [CURTAINs](https://arxiv.org/abs/2203.09470) with larger feature sets*
- **Model-agnostic search for dijet resonances with anomalous jet substructure in proton-proton collisions at $\sqrt{s}$ = 13 TeV**, CMS Collaboration (2024) ([arXiv:2412.03747](https://arxiv.org/abs/2412.03747)) — *first CMS AD search using methods from across the AD spectrum to search for dijet A$\rightarrow$BC resonances, ML details also found in ([arXiv:2512.20395](https://arxiv.org/abs/2512.20395))*
- **Anomaly detection search for new resonances decaying into a Higgs boson and a generic new particle X in hadronic final states using $\sqrt{s}$ = 13 TeV pp collisions with the ATLAS detector**, ATLAS Collaboration (2023) ([arXiv:2306.03637](https://arxiv.org/abs/2306.03637)) — *search for hadronically decaying Y$\rightarrow$HX resonances on Run 2 data using variational autoencoder-based anomaly detection*
- **Search for new phenomena in two-body invariant mass distributions using unsupervised machine learning for anomaly detection at $\sqrt{s}$ = 13 TeV with the ATLAS detector**, ATLAS Collaboration (2023) ([arXiv:2307.01612](https://arxiv.org/abs/2307.01612)) — *autoencoder-based resonant anomaly detection search in different two-body final states*

### Detector and data-quality monitoring

- **Detector monitoring with artificial neural networks at the CMS experiment at the CERN Large Hadron Collider**, Pol et al. (2018) ([arXiv:1808.00911](https://arxiv.org/abs/1808.00911)) — *supervised classifiers for known failure modes and convolutional autoencoders for unforeseen ones, applied to the CMS muon drift-tube chambers; an early demonstration of neural-network-based data-quality monitoring*
- **Fast kernel methods for data quality monitoring as a goodness-of-fit test**, Grosso et al. (2023)([arXiv:2303.05413](https://arxiv.org/pdf/2303.05413)) — *a kernel-based implementation of [NPLM](https://arxiv.org/pdf/2204.02317) to monitor drift tube detectors*
- **Anomaly Detection for Automated Data Quality Monitoring in the CMS Detector**, Brinkerhoff et al. (2025) ([arXiv:2501.13789](https://arxiv.org/pdf/2501.13789)) — *automated flagging of bad runs by comparing monitoring histograms with reference good runs, validated on a full year of CMS data; in this context simple statistical tests are proved more robust than an autoencoder*

## Benchmarks, datasets & software 


- **The LHC Olympics 2020: A Community Challenge for Anomaly Detection in High Energy Physics**, Kasieczka et al. (2021) ([arXiv:2101.08320](https://arxiv.org/abs/2101.08320)) — *LHC Olympics 2020 R&D and black-box datasets, with a leaderboard; R&D data set in ([zenodo:6466204](https://doi.org/10.5281/zenodo.6466204)) with additional background in ([zenodo:5759086](https://doi.org/10.5281/zenodo.5759086)), black-box data in ([zenodo:3547721](https://doi.org/10.5281/zenodo.3547721))*
- **The Dark Machines Anomaly Score Challenge: Benchmark Data and Model Independent Event Classification for the Large Hadron Collider**, Aarrestad et al. (2021) ([arXiv:2105.14027](https://arxiv.org/abs/2105.14027)) — *Dark Machines anomaly score challenge; complementary in signals and event representation; data in ([zenodo:3663386](https://doi.org/10.5281/zenodo.3663386), [zenodo:3961916](https://doi.org/10.5281/zenodo.3961916), [zenodo:4443150](https://doi.org/10.5281/zenodo.4443150))*
- **LHC physics dataset for unsupervised New Physics detection at 40 MHz**, Govorkova et al. (2021) ([arXiv:2107.02157](https://arxiv.org/abs/2107.02157)) — *the ADC2021 challenge dataset: background and several signal benchmarks represented as trigger-level objects, designed for real-time unsupervised AD; data in ([zenodo:5046388](https://doi.org/10.5281/zenodo.5046388), [zenodo:5055453](https://doi.org/10.5281/zenodo.5055453), [zenodo:5046446](https://doi.org/10.5281/zenodo.5046446), [zenodo:5061633](https://doi.org/10.5281/zenodo.5061633), [zenodo:5061688](https://doi.org/10.5281/zenodo.5061688), [zenodo:5070455](https://doi.org/10.5281/zenodo.5070455))*
- **CMS Dijet Anomaly Detection Dataset**, CMS Collaboration (2026) ([zenodo:16656501](https://doi.org/10.5281/zenodo.16656501)) — *Simulated data from [CMS dijet search](https://arxiv.org/abs/2412.03747)*


## Open Questions
- What do you do after an analysis? How do you interpret either positive or negative results? Limit setting on particular models cannot accurately reflect the broad sensitivity of model agnostic analyses but is currently how negative results get reported. Recasting AD analyses can be very difficult.
- What should the role of AD in analysis be? Should it be perfectly statistically calibrated to be as reliable as a traditional analysis? Or should it be used as a search light, pointing out interesting regions of phase space to be followed up on with more traditional methods?
- Anomaly detection is powerful when it is as model-agnostic as possible. How can the breadth of a search or even method development be reported properly when it is difficult to go beyond specific signal benchmarks?
- How do we give statistical guarantees for a learned selection? Background sculpting, the look-elsewhere effect over a scanned or learned selection, and systematic uncertainties all have to be controlled before a significance can be quoted, and there is no standard practice yet.
- How do we choose, or tune, a representation when the signal it should be sensitive to is unknown? The objective used to learn a representation or set its hyperparameters is not necessarily aligned with sensitivity to new physics.


## Further reading

- **Isolating Unisolated Upsilons with Anomaly Detection in CMS Open Data**, Gambhir et al. (2025) ([arXiv:2502.14036](https://arxiv.org/abs/2502.14036)) — *rediscovery of the Upsilon using [CATHODE](https://arxiv.org/abs/2109.00546) in CMS Open Data; also proposes reweighting events according to the anomaly score instead of cutting on it*
- **Non-resonant Anomaly Detection with Background Extrapolation**, Bai, Mastandrea and Nachman (2023) ([arXiv:2311.12924](https://arxiv.org/abs/2311.12924)) — *extends the background-template methods of the resonant subsection (reweighting, generation, morphing) to non-resonant signals, by extrapolating from a control region instead of interpolating between sidebands*
- **Data-Directed Search for New Physics based on Symmetries of the SM**, Birman et al. (2022) ([arXiv:2203.07529](https://arxiv.org/abs/2203.07529)) — *uses symmetries of the SM to split the data into two samples that should agree up to statistical fluctuations, giving a reference without simulation; regions with significant asymmetry become data-driven hypotheses to follow up with standard analyses*
- **Real-time Anomaly Detection at the L1 Trigger of CMS Experiment**, Gandrakota (2024) ([arXiv:2411.19506](https://arxiv.org/abs/2411.19506)) — *AXOL1TL (a VAE on Level-1 trigger objects) and CICADA (on calorimeter inputs) in the CMS Level-1 trigger; AXOL1TL was commissioned and took data in 2024*
- **The Mass-ive Issue: Anomaly Detection in Jet Physics**, Golling et al. (2023) ([arXiv:2303.14134](https://arxiv.org/abs/2303.14134)) — *VAE-based anomaly scores for jets are hard to decouple from the jet mass, which sculpts the spectrum a bump hunt relies on; the unsupervised counterpart of the problem [LaCATHODE](https://arxiv.org/abs/2210.14924) addresses*
- **Mass Unspecific Supervised Tagging (MUST) for boosted jets**, Aguilar-Saavedra, Joaquim and Seabra (2020) ([arXiv:2008.12792](https://arxiv.org/abs/2008.12792)) — *supervised taggers trained on a broad range of signals remain efficient on signals they were not trained on; the fully supervised end of the spectrum, as a contrast to the methods above*


## Cross-references

- Density estimators and flows are covered under [Generative models](../methods/generative.md).
- Real-time and trigger-level operation is under [Triggering](triggering.md).
- Significance and systematics are under [Uncertainty quantification](../methods/uncertainty.md).
- General pretrained representations that could be used for AD are under [Foundation models](../methods/foundation-models.md).
- Interpreting what a trained model has learned is under [Explainable AI](../methods/explainable-ai.md).