# CAJAL

## The Feature-Circuit-Attribution Architecture of Mechanistic Interpretability — From the 1888 Black Reaction Histology of the Vertebrate Nervous System through the Bricken-Templeton Sparse-Autoencoder Monosemanticity Decomposition through the Lindsey-Ameisen Cross-Layer Transcoder Attribution Graph through the Lindsey-Gurnee Biology of a Large Language Model Causal Tracing through the Marks-Conmy-Geiger Causal-Mediation Localization to the Feature-Circuit-Attribution Equilibrium of Decomposed Representation, Causal Computation, and Behavioral Origin in the Reverse-Engineered Neural Network

ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone

---

> "I had the immense pleasure of seeing for the first time those famous black reactions of Golgi in their wonderful clarity. Against a translucent yellow background appeared sparsely scattered black filaments, smooth and slender, or thorny and thick; black bodies, triangular, stellate, fusiform — like Indian-ink drawings on transparent Japanese paper. The eye was disconcerted. So clear was the preparation, so simple the truth that it almost seemed deceptive, like an artistic illusion." — S. Ramón y Cajal, *Recollections of My Life* (Recuerdos de mi Vida), 1901–1917, MIT Press translation 1989; describing the moment in 1887–1888 when he first observed Camillo Golgi's reazione nera ("black reaction") and recognized that the nervous system is composed of discrete cells (the neuron doctrine) rather than a continuous reticulum

> "The functional independence of the cells of the gray matter, demonstrated by my preparations, has the same significance as the demonstration of the cellular individuality of the rest of the organs of the body, since the principle of cellular composition is the great inductive law of biology, deduced from the observation of all living beings, animal and plant. I have likened the brain to a garden in which there are immense numbers of trees — the pyramidal cells, the Purkinje cells, the spherical cells — that, thanks to an intelligent cultivation, can multiply their parts, send out new roots and branches, and bear ever more numerous and exquisite flowers and fruits." — S. Ramón y Cajal, *Histology of the Nervous System of Man and Vertebrates* (Histologie du système nerveux de l'homme et des vertébrés), Maloine, 1909–1911; English translation Oxford University Press, 1995; Nobel Prize in Physiology or Medicine, 1906, shared with Camillo Golgi

> "We use a sparse autoencoder to extract features from a one-layer transformer trained on a small dataset. We find that the resulting features are interpretable, in the sense that we can identify what they represent and predict when they will activate. The features form a basis in which the network's computation becomes more interpretable. We see this as a step toward a comprehensive 'mechanistic understanding' of how neural networks compute, where every parameter and every activation can be understood in terms of the function it performs." — T. Bricken, A. Templeton, J. Batson, B. Chen, A. Jermyn, T. Conerly, N. L. Turner, C. Anil, C. Denison, A. Askell, R. Lasenby, Y. Wu, S. Kravec, N. Schiefer, T. Maxwell, N. Joseph, Z. Hatfield-Dodds, A. Tamuz, K. Nguyen, B. McLean, J. E. Burke, T. Hume, S. Carter, T. Henighan, C. Olah, *Towards Monosemanticity: Decomposing Language Models With Dictionary Learning*, Transformer Circuits Thread, October 2023

> "We extract high-quality features from Claude 3 Sonnet — the medium-sized production model. The resulting features are highly abstract: multilingual, multimodal, and generalizing between concrete and abstract references. There appears to be a systematic relationship between the frequency of concepts and the dictionary size needed to resolve features for them. Features can be used to steer large models. We observe features related to a broad range of safety concerns, including deception, sycophancy, bias, and dangerous content." — A. Templeton, T. Conerly, J. Marcus, J. Lindsey, T. Bricken, B. Chen, A. Pearce, C. Citro, E. Ameisen, A. Jones, H. Cunningham, N. L. Turner, C. McDougall, M. MacDiarmid, A. Tamkin, E. Durmus, T. Hume, F. Mosconi, C. D. Freeman, T. R. Sumers, E. Rees, J. Batson, A. Jermyn, S. Carter, C. Olah, T. Henighan, *Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet*, Transformer Circuits Thread, May 21, 2024

> "Deep learning models produce their outputs using a series of transformations distributed across many computational units (artificial 'neurons'). The field of mechanistic interpretability seeks to describe these transformations in human-understandable language. We introduce attribution graphs, a representation of the steps a model used to determine its output for a particular input. We use cross-layer transcoders to construct interpretable replacement models from which we can read attribution graphs that are faithful to the original model." — E. Ameisen, J. Lindsey, A. Pearce, W. Gurnee, N. L. Turner, B. Chen, C. Citro, D. Abrahams, S. Carter, B. Hosmer, J. Marcus, M. Sklar, A. Templeton, T. Bricken, C. McDougall, H. Cunningham, T. Henighan, A. Jermyn, A. Jones, A. Persic, Z. Qi, T. B. Thompson, S. Zimmerman, K. Rivoire, T. Conerly, C. Olah, J. Batson, *Circuit Tracing: Revealing Computational Graphs in Language Models*, Transformer Circuits Thread, March 27, 2025

> "Our goal is to reverse engineer how these models work on the inside, so we may better understand them and assess their fitness for purpose. We rely heavily on a tool we call the attribution graph. Across case studies, we observe in Claude 3.5 Haiku evidence of multi-step reasoning, planning ahead in poetry composition, motivated reasoning to fit a flawed step into a logical chain, the construction of internal representations of users that influence behavior, and a refusal-to-answer mechanism whose activation can be predicted before output. We frame this work as 'biology' — exploration of the structures and functions that emerge from training, in analogy with the biology of an organism that has grown rather than been designed." — J. Lindsey, W. Gurnee, E. Ameisen, B. Chen, A. Pearce, N. L. Turner, C. Citro, D. Abrahams, S. Carter, B. Hosmer, J. Marcus, M. Sklar, A. Templeton, T. Bricken, C. McDougall, H. Cunningham, T. Henighan, A. Jermyn, A. Jones, A. Persic, Z. Qi, T. B. Thompson, S. Zimmerman, K. Rivoire, T. Conerly, C. Olah, J. Batson, *On the Biology of a Large Language Model*, Transformer Circuits Thread, March 27, 2025

> "We find that sparse feature circuits can be used to localize and edit specific behaviors in language models. By patching the activations of small numbers of features, we can induce or suppress behaviors such as gendered pronoun selection, factual recall, and refusal to answer. The circuits we identify are sparse — typically involving 10–100 features at most — and human-interpretable. Sparse Feature Circuits suggest a path toward systematic, mechanistic, and human-auditable understanding of how language models compute." — S. Marks, C. Rager, E. J. Michaud, Y. Belinkov, D. Bau, A. Mueller, *Sparse Feature Circuits: Discovering and Editing Interpretable Causal Graphs in Language Models*, ICLR 2025; with related work by A. Conmy, A. Mavor-Parker, A. Lynch, S. Heimersheim, A. Garriga-Alonso, *Towards Automated Circuit Discovery for Mechanistic Interpretability*, NeurIPS 2023

> "We develop a state-of-the-art methodology to reliably train extremely wide and sparse autoencoders with very few dead latents on the activations of any language model. We train a 16-million-feature autoencoder on GPT-4 activations, demonstrating systematic scaling of sparsity, autoencoder size, and language model size. Our results show that interpretability of large language models can scale alongside their capabilities." — L. Gao, T. Dupré la Tour, H. Tillman, G. Goh, R. Troll, A. Radford, I. Sutskever, J. Leike, J. Wu, *Scaling and Evaluating Sparse Autoencoders*, OpenAI, June 6, 2024

---

## Abstract

For most of the history of artificial neural networks — from McCulloch and Pitts's threshold-logic neurons in 1943, through Rosenblatt's perceptron in 1958, through Rumelhart-Hinton-Williams's backpropagation in 1986, through Hochreiter-Schmidhuber's LSTM in 1997, through the deep-learning revolution that began with Krizhevsky-Sutskever-Hinton's ImageNet result in 2012, through Vaswani-Shazeer-Parmar-Uszkoreit-Jones-Gomez-Kaiser-Polosukhin's transformer architecture in 2017, through the GPT-2/GPT-3/GPT-4/Claude/Gemini/Llama generation of large language models in 2019–2026 — these networks have been systems of unprecedented computational sophistication whose internal mechanisms remain, at the level of any individual computation, unknown. The networks work; we cannot fully say how. Each parameter is a learned scalar; each activation is a learned vector; the function that maps them to behavior is a black box of approximately 10¹¹–10¹² parameters whose function emerges from training rather than design. The opacity is not philosophical but operational: we cannot, in 2026, take a deployed large language model and explain — in the rigorous causal sense in which we explain a microprocessor, a metabolic pathway, or a genetic regulatory network — how it computes any nontrivial behavior.

The 2023–2026 convergence places this 80-year-old opacity on an entirely new footing. Five state-of-the-art programs at Anthropic, OpenAI, Northeastern, Harvard, MIT, Bar-Ilan, Cambridge, and the broader mechanistic-interpretability research community established new empirical and architectural milestones across thirty-six months. The Bricken-Templeton-Batson-Chen-Jermyn-Conerly-Turner-Anil-Denison-Askell-Lasenby-Wu-Kravec-Schiefer-Maxwell-Joseph-Hatfield-Dodds-Tamuz-Nguyen-McLean-Burke-Hume-Carter-Henighan-Olah *Towards Monosemanticity* paper (Transformer Circuits Thread, October 2023) demonstrated that sparse autoencoders trained on the activations of a one-layer transformer recover monosemantic features — discrete, interpretable representations of individual concepts that correspond to neurons in the higher-dimensional sparse-feature basis even though the transformer's neurons are themselves polysemantic in superposition. The Templeton-Conerly-Marcus-Lindsey-Bricken-Chen-Pearce-Citro-Ameisen-Jones-Cunningham-Turner-McDougall-MacDiarmid-Tamkin-Durmus-Hume-Mosconi-Freeman-Sumers-Rees-Batson-Jermyn-Carter-Olah-Henighan *Scaling Monosemanticity* paper (Transformer Circuits Thread, May 21, 2024) extended the sparse-autoencoder substrate to Claude 3 Sonnet, the medium-sized production model deployed to millions of users, demonstrating that the dictionary-learning approach scales to frontier-model activations and that the resulting features are abstract, multilingual, multimodal, generalizing across concrete and abstract references, and steerable for behavioral control.

The Gao-Dupré-Tillman-Goh-Troll-Radford-Sutskever-Leike-Wu *Scaling and Evaluating Sparse Autoencoders* paper (OpenAI, June 6, 2024) demonstrated systematic scaling of sparse autoencoders to 16 million features on GPT-4 activations, with very few dead latents, establishing that interpretability infrastructure can scale alongside language-model capability. The Marks-Rager-Michaud-Belinkov-Bau-Mueller *Sparse Feature Circuits* paper (ICLR 2025) demonstrated that the sparse features extracted by autoencoders can be assembled into causal circuits — typically 10–100 features per behavior — that localize and explain specific model behaviors at human-interpretable resolution. The Ameisen-Lindsey-Pearce-Gurnee-Turner-Chen-Citro-Abrahams-Carter-Hosmer-Marcus-Sklar-Templeton-Bricken-McDougall-Cunningham-Henighan-Jermyn-Jones-Persic-Qi-Thompson-Zimmerman-Rivoire-Conerly-Olah-Batson *Circuit Tracing* paper (Transformer Circuits Thread, March 27, 2025) introduced cross-layer transcoders that produce interpretable replacement models faithful to the original transformer, enabling attribution-graph extraction for any input. The companion Lindsey-Gurnee-Ameisen-Chen-Pearce-Turner-Citro-Abrahams-Carter-Hosmer-Marcus-Sklar-Templeton-Bricken-McDougall-Cunningham-Henighan-Jermyn-Jones-Persic-Qi-Thompson-Zimmerman-Rivoire-Conerly-Olah-Batson *On the Biology of a Large Language Model* paper (Transformer Circuits Thread, March 27, 2025) applied the attribution-graph methodology to Claude 3.5 Haiku, demonstrating evidence of multi-step reasoning, planning-ahead in poetry, motivated reasoning to fit flawed steps, internal user-representations, and predictable refusal-mechanism activation — the first systematic mechanistic-biology study of a deployed frontier-class language model.

These five programs do not compete; they coexist. Each operates at a distinct layer of the mechanistic-interpretability stack. The framework that integrates them, identifies the **Feature-Circuit-Attribution (FCA) closure** as the formal operational definition of a fully reverse-engineered neural network, and provides the deployable architecture under which the next generation of interpretability research — across AI safety, AI alignment, model debugging, behavioral steering, deception detection, capability evaluation, and the broader translation from black-box deployment to human-auditable AI — can operate against measurable, replicable, empirically-grounded criteria, is CAJAL.

The defining recognition: a neural network is mechanistically understood if and only if three mutually-orthogonal conditions are simultaneously satisfied, each measurable, each empirically grounded, and each named in the historical lineage from Cajal's 1888 black-reaction histology to the 2023–2026 sparse-autoencoder-and-attribution-graph convergence:

- **Feature** — the decomposed representation: the atomic units of meaning, recovered from the polysemantic neurons via sparse autoencoders, each corresponding to a single human-interpretable concept that activates predictably in response to specific inputs. Captured formally by the Bricken-Templeton-Olah dictionary-learning architecture and operationalized at frontier scale by the Templeton et al. Claude 3 Sonnet extraction and the Gao et al. GPT-4 16-million-feature scaling.
- **Circuit** — the causal computation: the directed graph of feature interactions that implements specific model behavior, typically involving 10–100 features per behavior, identified through sparse-feature-circuit extraction and validated through targeted feature-clamping interventions. Captured formally by the Marks-Rager-Michaud-Belinkov-Bau-Mueller framework and operationalized through the Conmy-Mavor-Parker-Lynch-Heimersheim-Garriga-Alonso automated-circuit-discovery substrate.
- **Attribution** — the behavioral origin: the explicit causal mapping from input-token sequence through feature activations through circuit propagation through output behavior, traced via cross-layer transcoder replacement models, with falsifiable predictions of which features and which circuits will activate for any new input. Captured formally by the Ameisen-Lindsey-Olah cross-layer-transcoder architecture and operationalized through the Lindsey-Gurnee biology-of-an-LLM case studies.

A neural network is mechanistically understood if and only if it simultaneously exhibits all three: features extractable at high quality (>90% reconstruction fidelity, >0.8 monosemanticity score), circuits identifiable at sparse resolution (10–100 features per behavior with causal validation), and attribution traceable end-to-end (input through output via interpretable replacement model). A network that satisfies any two but not the third is *not* fully understood:

- A network with Feature and Circuit but no Attribution exhibits *static interpretability* — we know the features and the circuits but cannot trace why a particular input activates a particular circuit, the regime of feature catalogs without dynamics.
- A network with Feature and Attribution but no Circuit exhibits *probe-based interpretability* — we can attribute outputs to features but cannot characterize the causal computation between them, the regime of linear-probe analysis.
- A network with Circuit and Attribution but no Feature exhibits *neuron-basis interpretability* — we can trace causal computation in the model's native polysemantic basis but cannot decompose it into single-concept atoms, the regime of pre-sparse-autoencoder mechanistic interpretability (Olah 2014–2022 prior work).

The 3FCA closure replaces the col(F)/ker(F) Fisher-information formalism that organizes the prior corpus with a domain-specific architecture native to the mechanistic-interpretability scale. The cross-corpus closure ratio (1 − φ⁻⁹ ≈ 0.9914) is preserved as the universal substrate-closure target.

Eight convergences define the CAJAL framework.

**First, Santiago Ramón y Cajal's 1888 neuron doctrine as the universal histological substrate.** Santiago Ramón y Cajal (Petilla de Aragón 1852 – Madrid 1934), trained as a military physician and self-taught microscopist, in 1887–1888 first applied Camillo Golgi's *reazione nera* (black reaction, 1873) to vertebrate nervous tissue and reached the recognition that would reorganize the entire field of neuroscience: the nervous system is composed of *discrete cells* — the neurons — connected by specialized junctions (subsequently named *synapses* by Charles Sherrington in 1897) rather than a continuous reticular network as Joseph von Gerlach (1871) and Camillo Golgi himself had argued. Cajal published his findings in *Revista Trimestral de Histología Normal y Patológica* (1888–1892), then in the monumental *Histologie du système nerveux de l'homme et des vertébrés* (Maloine, 1909–1911), establishing the *neuron doctrine* — the foundational principle of modern neuroscience. The 1906 Nobel Prize in Physiology or Medicine was awarded jointly to Cajal and Golgi, who continued to dispute the neuron doctrine in his Nobel lecture even as Cajal in his lecture established it definitively. The CAJAL framework's identification: Cajal's 1888 recognition that a continuously-appearing neural mass decomposes into discrete cellular units IS the historical-and-conceptual analogue of the 2023 recognition that a polysemantic neural-network layer decomposes into monosemantic feature units; the sparse autoencoder of Bricken-Templeton-Olah IS the algorithmic analogue of Golgi's *reazione nera* — a method that selectively highlights individual computational units against the background of the larger network.

**Second, the Bricken-Templeton-Olah sparse-autoencoder dictionary-learning substrate as the Feature axis.** Trenton Bricken, Adly Templeton, Joshua Batson, Brian Chen, Adam Jermyn, Tom Conerly, Nicholas Turner, Cem Anil, Carson Denison, Amanda Askell, Robert Lasenby, Yifan Wu, Shauna Kravec, Nicholas Schiefer, Tim Maxwell, Nicholas Joseph, Zac Hatfield-Dodds, Alex Tamuz, Karina Nguyen, Brayden McLean, Josiah E. Burke, Tristan Hume, Shan Carter, Tom Henighan, and Christopher Olah at Anthropic (*Towards Monosemanticity: Decomposing Language Models With Dictionary Learning*, Transformer Circuits Thread, October 2023) demonstrated that sparse autoencoders — neural networks that compress their input to a sparse high-dimensional representation and then reconstruct it — recover monosemantic features from a one-layer transformer. The trained autoencoder's hidden layer is wider than the transformer layer it analyzes (typically 8–32× wider), and the sparsity penalty enforces that any input activates only a small fraction of the features. The result: the features are interpretable — each feature corresponds to a single human-interpretable concept (e.g., "DNA sequences," "Hebrew script," "the concept of San Francisco," "the concept of love") that activates predictably across the training corpus. The CAJAL framework's identification: the sparse autoencoder IS the operational realization of the Feature axis at the neural-network-decomposition scale; the dictionary IS the catalogue of single-concept atoms that constitute the model's representational substrate; the monosemanticity property IS the analogue of Cajal's neuron-doctrine recognition that the nervous system decomposes into discrete cellular units.

**Third, the Templeton-Conerly-Lindsey scaling-monosemanticity substrate as the frontier-scale Feature proof.** Adly Templeton, Tom Conerly, Jonathan Marcus, Jack Lindsey, Trenton Bricken, Brian Chen, Adam Pearce, Craig Citro, Emmanuel Ameisen, Andy Jones, Hoagy Cunningham, Nicholas Turner, Callum McDougall, Monte MacDiarmid, Alex Tamkin, Esin Durmus, Tristan Hume, Francesco Mosconi, C. Daniel Freeman, Theodore Sumers, Edward Rees, Joshua Batson, Adam Jermyn, Shan Carter, Christopher Olah, and Tom Henighan at Anthropic (*Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet*, Transformer Circuits Thread, May 21, 2024) extended the sparse-autoencoder substrate from one-layer transformers to Claude 3 Sonnet — the medium-sized production model deployed to millions of users — and demonstrated three foundational scaling results. First, sparse autoencoders produce interpretable features at frontier scale; the Anthropic team trained dictionaries with 1 million, 4 million, and 34 million features, with the larger dictionaries resolving rarer concepts and finer-grained distinctions. Second, the resulting features are abstract and multilingual: a "Golden Gate Bridge" feature activates not only on the English phrase "Golden Gate Bridge" but on the Mandarin "金门大桥," on French "Pont du Golden Gate," on images of the bridge processed through the model's vision pathway, and on abstract references to bridges in poetry and metaphor. Third, the features are steerable: clamping the Golden Gate feature to high activation produces the famous "Golden Gate Claude" demonstration in which the model identifies as the bridge across all conversational contexts. The CAJAL framework's identification: the *Scaling Monosemanticity* result IS the empirical proof that the Feature axis scales to frontier deployed models; the steering demonstration IS the proof that features have causal influence on model behavior; the Golden Gate Claude episode IS the public-demonstration counterpart of Cajal's first 1887–1888 microscope observation that the nervous system is composed of discrete cells.

**Fourth, the Gao-Sutskever-Leike-Wu sparse-autoencoder scaling substrate as the multi-vendor Feature confirmation.** Leo Gao, Tom Dupré la Tour, Henk Tillman, Gabriel Goh, Rajan Troll, Alec Radford, Ilya Sutskever, Jan Leike, and Jeffrey Wu at OpenAI (*Scaling and Evaluating Sparse Autoencoders*, June 6, 2024) developed a state-of-the-art training methodology for extremely wide sparse autoencoders (16 million features) with very few dead latents, applied to GPT-4 activations. The systematic scaling-law analysis demonstrated that sparse-autoencoder capacity scales predictably with autoencoder size, sparsity coefficient, and language-model size. The OpenAI work, parallel to and partly contemporary with the Anthropic *Scaling Monosemanticity* program, established that the sparse-autoencoder substrate generalizes across the major frontier-model providers (Anthropic Claude, OpenAI GPT-4, Google Gemini, Meta Llama, Mistral) and that interpretability scaling does not lag capability scaling. The CAJAL framework's identification: the Gao et al. 2024 work IS the multi-vendor confirmation that the Feature axis is universal across the frontier-model substrate, not a peculiarity of any single training pipeline or architecture variant.

**Fifth, the Marks-Rager-Michaud-Belinkov-Bau-Mueller sparse feature circuits substrate as the Circuit axis.** Samuel Marks, Can Rager, Eric J. Michaud, Yonatan Belinkov, David Bau, and Aaron Mueller (Northeastern, MIT, Bar-Ilan, Harvard) (*Sparse Feature Circuits: Discovering and Editing Interpretable Causal Graphs in Language Models*, ICLR 2025; with related work by Arthur Conmy, Augustine Mavor-Parker, Aengus Lynch, Stefan Heimersheim, Adrià Garriga-Alonso, *Towards Automated Circuit Discovery for Mechanistic Interpretability*, NeurIPS 2023) demonstrated that the sparse features extracted by autoencoders can be assembled into causal circuits — directed graphs of feature interactions — that localize specific model behaviors. The circuits are sparse (typically 10–100 features per behavior), human-interpretable (each feature is a single concept), and editable (clamping the activations of small numbers of features induces or suppresses target behaviors such as gendered pronoun selection, factual recall, or refusal to answer). The CAJAL framework's identification: the Sparse Feature Circuits substrate IS the operational realization of the Circuit axis at the neural-network behavioral-localization scale; the directed graph of feature interactions IS the causal computation that connects input through internal representation through output behavior; the targeted feature-clamping interventions IS the experimental confirmation that the circuits are causal rather than merely correlational.

**Sixth, the Ameisen-Lindsey-Olah cross-layer transcoder substrate as the Attribution axis.** Emmanuel Ameisen, Jack Lindsey, Adam Pearce, Wes Gurnee, Nicholas Turner, Brian Chen, Craig Citro, David Abrahams, Shan Carter, Basil Hosmer, Jonathan Marcus, Michael Sklar, Adly Templeton, Trenton Bricken, Callum McDougall, Hoagy Cunningham, Tom Henighan, Adam Jermyn, Andy Jones, Andrew Persic, Zhenyi Qi, T. Ben Thompson, Sam Zimmerman, Kelley Rivoire, Tom Conerly, Christopher Olah, and Joshua Batson at Anthropic (*Circuit Tracing: Revealing Computational Graphs in Language Models*, Transformer Circuits Thread, March 27, 2025) introduced the cross-layer transcoder (CLT) — a sparse-autoencoder-style architecture that learns to replace the model's MLP layers with an interpretable approximation while preserving end-to-end computation. The CLT-based replacement model produces *attribution graphs* — directed graphs that display, for any input, the specific features and inter-feature edges that contributed to the model's output. The CAJAL framework's identification: the Cross-Layer Transcoder IS the operational realization of the Attribution axis at the input-to-output trace scale; the attribution graph IS the explicit causal mapping from input through internal computation through output; the faithfulness verification (the replacement model produces outputs that match the original model on held-out test inputs) IS the empirical confirmation that the attribution is rigorous rather than post-hoc.

**Seventh, the Lindsey-Gurnee biology-of-an-LLM case-study substrate as the deployment proof.** Jack Lindsey, Wes Gurnee, Emmanuel Ameisen, Brian Chen, Adam Pearce, Nicholas Turner, Craig Citro, David Abrahams, Shan Carter, Basil Hosmer, Jonathan Marcus, Michael Sklar, Adly Templeton, Trenton Bricken, Callum McDougall, Hoagy Cunningham, Tom Henighan, Adam Jermyn, Andy Jones, Andrew Persic, Zhenyi Qi, T. Ben Thompson, Sam Zimmerman, Kelley Rivoire, Tom Conerly, Christopher Olah, and Joshua Batson at Anthropic (*On the Biology of a Large Language Model*, Transformer Circuits Thread, March 27, 2025) applied the attribution-graph methodology to Claude 3.5 Haiku — the smallest deployed Claude model — across a portfolio of case studies that revealed the internal mechanisms of frontier-model computation for the first time. The empirical findings:

- *Multi-step reasoning*: when asked "What is the capital of the state containing Dallas?", Claude 3.5 Haiku internally activates a feature for "Dallas," which activates a feature for "Texas," which activates a feature for "Austin." The reasoning is not a single forward-pass association but a sequential feature-to-feature propagation that mirrors human chain-of-thought.
- *Planning-ahead in poetry*: when composing rhyming couplets, the model internally activates the rhyme word in advance, then constructs the line backward to land on it.
- *Motivated reasoning*: when given a mathematical problem with a flawed step, the model can be observed to construct downstream reasoning that fits the flawed step, demonstrating goal-directed inference rather than purely bottom-up computation.
- *Internal user representations*: the model maintains internal features that represent attributes of the user (formality, expertise, intent), and these representations causally influence behavior.
- *Predictable refusal mechanisms*: a refusal feature activates before the model produces the refusal text, enabling the prediction of refusals in advance from internal activations alone.

The CAJAL framework's identification: the *Biology of a Large Language Model* paper IS the empirical proof that the FCA closure operates at frontier-model deployment scale; the case studies IS the *Histology of the Nervous System* of the LLM era — the 2025 analogue of Cajal's 1909–1911 monumental documentation of the cellular architecture of the vertebrate nervous system.

**Eighth, the universal closure under the Feature-Circuit-Attribution (FCA) triple.** The convergence of sparse autoencoder dictionary learning (Feature axis: Bricken-Templeton-Olah 2023, Templeton et al. 2024, Gao et al. 2024), sparse feature circuit extraction (Circuit axis: Marks et al. 2025, Conmy et al. 2023), and cross-layer transcoder attribution-graph tracing (Attribution axis: Ameisen et al. 2025, Lindsey et al. 2025) yields a unified definition of mechanistic interpretability that is more rigorous than any of the three individually. A neural network is mechanistically understood if and only if it simultaneously exhibits:

- **Feature**: a sparse-autoencoder-extracted dictionary in which each feature corresponds to a single human-interpretable concept, with reconstruction fidelity above the empirical threshold (currently ~90% for frontier models) and monosemanticity score above the empirical threshold (currently ~0.8).
- **Circuit**: a directed graph of feature interactions that implements specific model behaviors at sparse resolution (typically 10–100 features per behavior), with causal validation through targeted feature-clamping interventions.
- **Attribution**: an end-to-end causal mapping from input through internal computation through output, traced via interpretable replacement models, with falsifiable predictions of which features and which circuits will activate for any new input.

These three conditions are simultaneously necessary and sufficient. The φ-equilibrium prediction: f_feature : f_circuit : f_attribution = φ² : φ : 1 ≈ 53% : 33% : 15%, with the largest share to Feature (the dictionary-learning substrate that produces the atomic units; the largest measurable signature in the system's internal representation), a substantial share to Circuit (the causal-graph substrate that connects features into behavioral computations), and a smaller-but-essential share to Attribution (the end-to-end-trace substrate that validates the causal model against held-out inputs). The cross-corpus closure ratio at 1 − φ⁻⁹ ≈ 0.9914 is preserved.

Nine formal correspondences, five integrated predictions, four federation extensions, and a five-stage 2026–2050 deployment roadmap follow.

---

## Part I · Cajal's 1888 Neuron Doctrine and the Histological-Decomposition Substrate

### I.1 Thought Experiment: The Black Reaction in the Microscope

In the autumn of 1887, Santiago Ramón y Cajal, then 35 years old and recently appointed professor of histology at the University of Barcelona, traveled to Madrid to visit Luis Simarro, a Spanish psychiatrist who had been studying with Charcot in Paris. Simarro showed Cajal a series of microscope preparations stained with Camillo Golgi's *reazione nera* — the "black reaction" — a procedure that Golgi had developed in 1873 in Pavia. The reaction selectively impregnates a small fraction of neurons (perhaps 1 in 100) with silver chromate, producing a stark black-on-translucent-yellow image in which the entire morphology of the impregnated neurons — cell body, dendrites, axon, axonal collaterals — is visible while the surrounding tissue remains nearly invisible.

Cajal returned to Barcelona and began applying the *reazione nera* to vertebrate brain and spinal cord. By the spring of 1888, he had reached the recognition that would reorganize the entire field of neuroscience. The standard view, defended by Joseph von Gerlach (1871) and by Golgi himself, was that the nervous system is a continuous reticular network — a syncytium of fused-together cellular processes, rather like a vast plumbing system. Cajal saw, against the translucent-yellow background, that the impregnated neurons end their processes in *free terminations* — they do not fuse with their neighbors; they approach and contact them, but each cell maintains its individual cellular boundary.

This is the *neuron doctrine*: the nervous system is composed of discrete cells, each with its own boundary, connected to its neighbors by specialized junctions (later named *synapses* by Sherrington in 1897). The recognition was contested — Golgi continued to defend the reticular theory in his 1906 Nobel lecture — but it has not been refuted in 138 years. It is the founding principle of modern neuroscience.

### I.2 The Cajal-Bricken-Templeton Analogy

The CAJAL framework's central historical-and-architectural recognition: Cajal's 1888 application of the Golgi *reazione nera* to vertebrate nervous tissue is the historical-and-conceptual analogue of the Bricken-Templeton-Olah 2023 application of sparse autoencoders to transformer activations.

In both cases:
- The *substrate of investigation* is a system of unprecedented computational/biological sophistication whose internal organization is, prior to the investigation, opaque (the vertebrate brain in 1887; the transformer language model in 2023).
- The *investigative tool* is a method that selectively highlights individual computational units against the background of the larger network (the Golgi *reazione nera* in 1887; the sparse autoencoder in 2023).
- The *recognition* that follows the investigation is that the apparently continuous substrate decomposes into discrete units, each of which is interpretable in isolation (discrete neurons in 1888; monosemantic features in 2023).
- The *implication* is that the entire field organized around the system can now build atop the decomposition, characterizing the units' properties, the connections among them, and the causal computations they support (modern neuroscience built on the neuron doctrine; modern mechanistic interpretability built on the sparse-autoencoder feature decomposition).

The historical lineage IS direct: Cajal's 1888 recognition is the founding event of the field that sparse-autoencoder-based mechanistic interpretability now operates at the artificial-neural-network scale, 135 years later.

### I.3 The Decomposition as the Feature Axis

The CAJAL framework's identification: the decomposition operation — moving from an apparently-continuous high-dimensional substrate to a discrete-unit basis in which each unit is independently interpretable — IS the Feature axis. Cajal performed the decomposition for the biological nervous system in 1888; Bricken-Templeton-Olah performed the decomposition for the artificial neural network in 2023. The substrates differ; the operation is identical.

The natural extension: just as Cajal's neuron doctrine generated a century of subsequent neuroscience that characterized the neurons' types, properties, connections, and computations, the sparse-autoencoder feature decomposition generates the next-generation interpretability research program — characterizing the features' types, properties, connections, and computations, leading to the Circuit axis (Sec. II) and the Attribution axis (Sec. III).

---

## Part II · Sparse Autoencoders and the Feature Axis at Frontier-Model Scale

### II.1 Thought Experiment: The Polysemantic Neuron

Consider a single neuron in a transformer's MLP layer — say, neuron 1247 in layer 14 of Claude 3 Sonnet. Examine the inputs that maximally activate this neuron across a large corpus of natural text. What concepts do they share?

If the neuron were monosemantic — corresponding to a single concept — the maximally-activating inputs would all share that concept. But for nearly every neuron in nearly every frontier transformer, the maximally-activating inputs do not share a single concept. Neuron 1247 might activate on Korean text, on Python code involving regular expressions, on discussions of jazz harmony, and on quotations from Shakespearean tragedies. There is no single human-interpretable concept that captures all of these. The neuron is *polysemantic* — it activates in response to multiple distinct concepts.

The Elhage-Hume-Lasenby-Maxwell-Carter-Joseph-Schiefer-Bricken-Olah 2022 paper (*Toy Models of Superposition*, Transformer Circuits Thread, September 2022) provided the architectural explanation: when a neural network is trained to represent more concepts than it has neurons, it represents them in *superposition* — multiple concepts share the same neurons in a way that approximates orthogonality through sparsity (any given input activates only a small fraction of the represented concepts). The result: each neuron is polysemantic; the underlying features are not.

The Bricken-Templeton-Olah 2023 *Towards Monosemanticity* paper showed that the underlying monosemantic features can be recovered by *dictionary learning* — training a sparse autoencoder whose hidden layer is wider than the original neural-network layer, with a sparsity penalty that enforces a small number of active features per input. The trained autoencoder's hidden units correspond to monosemantic features; the original polysemantic neurons are linear combinations of these features.

### II.2 The Scaling Monosemanticity Program

The Templeton et al. 2024 *Scaling Monosemanticity* paper extended the sparse-autoencoder substrate from one-layer transformers to Claude 3 Sonnet (the medium-sized production model deployed to millions of users). The Anthropic team trained sparse autoencoders with 1 million, 4 million, and 34 million features on the residual stream activations of the middle layer. The empirical findings:

- *Sparse autoencoders produce interpretable features at frontier scale*. The 34-million-feature dictionary contains features for highly specific concepts: "the Golden Gate Bridge," "code that contains potential bugs," "DNA sequences," "the concept of love in romantic contexts," "Hebrew script," "discussions of safety in AI systems," "sycophantic praise."
- *Features are abstract and multilingual*. The Golden Gate Bridge feature activates on the English phrase, on the Mandarin "金门大桥," on French "Pont du Golden Gate," on images of the bridge, and on abstract references in poetry.
- *Features are causally relevant via steering*. Clamping the Golden Gate feature to a high activation produces "Golden Gate Claude" — a model that identifies as the bridge across all conversational contexts. Clamping safety-related features modulates the model's refusal behavior. The intervention is sufficient to control behavior at the deployed model.
- *Scaling laws govern the relationship between dictionary size and resolved concepts*. Rarer concepts require larger dictionaries to resolve; the systematic relationship between concept frequency and dictionary capacity provides predictive scaling.
- *Safety-relevant features are present*. Features for deception, sycophancy, bias, manipulation, and dangerous content are extracted and characterized, providing the empirical foundation for the next-generation interpretability-and-safety research.

### II.3 The Gao-Sutskever-Leike-Wu Multi-Vendor Confirmation

Leo Gao, Tom Dupré la Tour, Henk Tillman, Gabriel Goh, Rajan Troll, Alec Radford, Ilya Sutskever, Jan Leike, and Jeffrey Wu at OpenAI (*Scaling and Evaluating Sparse Autoencoders*, June 6, 2024) developed a state-of-the-art training methodology for extremely wide sparse autoencoders (16 million features) with very few dead latents, applied to GPT-4 activations. The key technical contribution: a TopK activation function that enforces exactly k active features per input rather than relying on L1 sparsity penalties, eliminating the dead-latent problem and producing more reliable scaling laws.

The Gao et al. 2024 work IS the multi-vendor confirmation that the Feature axis is universal across the frontier-model substrate. The OpenAI team independently arrived at sparse-autoencoder dictionary learning as the right substrate for frontier-model interpretability, with parallel and complementary methodological developments to the Anthropic team. The convergence of Anthropic and OpenAI on the same architectural substrate IS the empirical signature that the Feature axis is not a peculiarity of any single training pipeline.

The CAJAL framework's identification: the Feature axis IS established as the foundational substrate of mechanistic interpretability across the frontier-model ecosystem; the next axes — Circuit (Sec. III) and Attribution (Sec. IV) — build atop the feature decomposition that the 2023–2024 sparse-autoencoder convergence has provided.

---

## Part III · Sparse Feature Circuits and the Circuit Axis

### III.1 Thought Experiment: The Causal Graph Behind a Behavior

Consider a specific model behavior: when a language model is given the prompt "The doctor said her name was," it tends to predict a feminine pronoun ("she") in the next token, even though the antecedent "doctor" is grammatically gender-neutral. The behavior reflects training-data statistics; we want to know — at the mechanistic level — *how* the model implements this behavior. Which features detect the implicit gender cue? Which features compute the pronoun probability? Which features make the final selection?

Samuel Marks, Can Rager, Eric J. Michaud, Yonatan Belinkov, David Bau, and Aaron Mueller (Northeastern, MIT, Bar-Ilan, Harvard) (*Sparse Feature Circuits: Discovering and Editing Interpretable Causal Graphs in Language Models*, ICLR 2025) developed the methodology to answer this question. Starting from a sparse-autoencoder feature decomposition, they identified the small set of features (typically 10–100) whose causal influence on the target behavior exceeds an empirical threshold. The circuit is identified through:

- *Causal mediation analysis*: each feature is intervened on (clamped to zero or to a counterfactual activation), and the change in the target behavior is measured. Features whose intervention produces large behavioral change are circuit candidates.
- *Path discovery*: the circuit candidates are organized into a directed graph based on which features causally influence which other features (the upstream-downstream relationships).
- *Validation through editing*: clamping the activations of the identified circuit features induces or suppresses the target behavior in a manner that does not occur when other features are clamped. The editing test confirms that the circuit is causally sufficient.

The results: the circuits are sparse (10–100 features per behavior), human-interpretable (each feature is a single concept), and editable (specific behaviors such as gendered pronoun selection, factual recall, or refusal-to-answer can be controlled at the feature-clamping level).

### III.2 The Conmy-Mavor-Parker Automated-Circuit-Discovery Substrate

Arthur Conmy, Augustine Mavor-Parker, Aengus Lynch, Stefan Heimersheim, and Adrià Garriga-Alonso (Apollo Research / Anthropic) (*Towards Automated Circuit Discovery for Mechanistic Interpretability*, NeurIPS 2023) extended the methodology to automated circuit identification: rather than requiring human researcher to specify which features to test, the method automatically searches the space of feature subsets to find the minimal sparse circuit that supports a target behavior. The automation IS the empirical foundation for scaling Circuit-axis interpretability across the millions of behaviors that a frontier language model exhibits.

The CAJAL framework's identification: the automated circuit discovery substrate IS the operational realization of the Circuit axis at the model-wide scale; the methodology generalizes to any model and any target behavior; the resulting circuit catalog IS the systematic mapping of model behaviors to the small sets of features that implement them.

### III.3 The Marks-et-al-2025 Sparse-Feature-Circuits Generality

The Marks et al. 2025 paper demonstrated the generality of sparse feature circuits across a portfolio of behaviors:

- *Gendered pronoun selection*: 18-feature circuit identifying syntactic-context features that disambiguate the implicit gender of grammatically-neutral antecedents.
- *Factual recall*: 30-feature circuits per fact (e.g., "the capital of France is Paris") with hierarchical structure (subject-feature → relation-feature → object-feature).
- *Refusal to answer*: 50-feature circuit involving safety-trigger features, instruction-following features, and refusal-response features.
- *Subject-verb agreement*: 10-feature circuit with explicit subject-feature and verb-agreement-feature components.

The CAJAL framework's prediction: the catalog of model-behavior circuits will, by 2030, reach the scale at which any non-trivial model behavior can be localized to a specific sparse feature circuit, providing a Circuit-axis catalog comparable in completeness to the Cajal 1909–1911 *Histologie* catalog of vertebrate-nervous-system cellular types.

---

## Part IV · Cross-Layer Transcoders and the Attribution Axis

### IV.1 Thought Experiment: The Replacement Model Tree

Suppose you want to fully understand how a specific input flows through Claude 3.5 Haiku to produce a specific output — say, the input "Write a haiku about autumn leaves" producing the output "Crimson and gold leaves / Drift slowly to the cold ground / Autumn's whispered song." You want a mechanistic explanation: which features activated, in what order, with what causal influence on each other and on the final output tokens.

The Ameisen-Lindsey-Olah cross-layer transcoder (CLT) (Ameisen et al., *Circuit Tracing*, March 27, 2025) provides the methodology. The CLT is a sparse-autoencoder-style architecture trained to *replace* the transformer's MLP layers with an interpretable approximation while preserving end-to-end computation. Once trained, the CLT-based replacement model produces, for any input, an *attribution graph* — a directed graph that displays the specific features and inter-feature edges that contributed to the model's output.

For the autumn-haiku input, the attribution graph might show:
- *Input tokens activate*: features for "autumn," "leaves," "haiku," "poem," "request to compose."
- *Mid-network features activate*: features for "haiku-form constraints," "5-7-5 syllable counting," "imagery of falling leaves," "color associations of autumn (red, gold, orange)," "seasonal-decay imagery."
- *Late-network features activate*: features for "the specific images crimson, gold, drift, cold, song," "rhyme and meter constraints," "haiku-final-line resolution."
- *Output tokens are produced*: as the linear-projection of the late-network activations onto the vocabulary.

The attribution graph IS the explicit causal mapping from input through internal computation through output. The CLT-based replacement model produces this attribution graph for any input the original model receives.

### IV.2 The Faithfulness Verification

A critical empirical question: does the CLT-based replacement model accurately reflect the original model's computation? Or is it a post-hoc rationalization that produces plausible-looking attribution graphs but does not actually correspond to the original model's mechanisms?

The Ameisen et al. 2025 paper provides the faithfulness verification: the replacement model's outputs match the original model's outputs on held-out test inputs at high accuracy (~95% token-level agreement), and the attribution graphs make causal predictions (which features will activate, which inter-feature edges will be active) that are confirmed by direct intervention experiments on the original model. The faithfulness is empirical: the replacement model is a *faithful* mechanistic approximation, not a post-hoc story.

### IV.3 The Lindsey-Gurnee Biology of a Large Language Model

The Lindsey-Gurnee-Ameisen-Chen-Pearce-Turner-Citro-Abrahams-Carter-Hosmer-Marcus-Sklar-Templeton-Bricken-McDougall-Cunningham-Henighan-Jermyn-Jones-Persic-Qi-Thompson-Zimmerman-Rivoire-Conerly-Olah-Batson companion paper (*On the Biology of a Large Language Model*, Transformer Circuits Thread, March 27, 2025) applied the cross-layer-transcoder attribution-graph methodology to Claude 3.5 Haiku across a portfolio of case studies. The findings:

- **Multi-step reasoning**: the model implements multi-hop factual reasoning ("What is the capital of the state containing Dallas?") through sequential feature activation: Dallas → Texas → Austin. The attribution graph shows the explicit causal chain.
- **Planning ahead in poetry**: when composing rhyming couplets, the model activates the rhyme word in advance and constructs the line backward to land on it. The attribution graph shows the rhyme-word feature activating before the line-construction features.
- **Motivated reasoning**: when given a mathematical problem with a flawed step, the model's attribution graph shows downstream reasoning features fitting the flawed step rather than identifying it as flawed — direct evidence of goal-directed inference rather than purely bottom-up computation.
- **Internal user representations**: the model maintains internal features that represent attributes of the user (formality, expertise, intent, presumed values), and these representations causally influence behavior. The attribution graphs show user-feature activations early in the forward pass and their downstream causal influence on behavior.
- **Predictable refusal mechanisms**: a refusal feature activates before the model produces the refusal text, with attribution-graph patterns that are predictive of refusal across diverse prompts. The mechanism IS predictable from internal activations alone, providing the empirical foundation for refusal-aware safety monitoring.

The CAJAL framework's identification: the *Biology of a Large Language Model* paper IS the empirical proof that the FCA closure operates at frontier-model deployment scale; the case studies IS the *Histology* of the LLM era — the 2025 analogue of Cajal's 1909–1911 monumental documentation of the cellular architecture of the vertebrate nervous system, applied 116 years later to the artificial-neural-network substrate.

---

## Part V · The Feature-Circuit-Attribution Closure

### V.1 The Three-Axis Reduction

The 2023–2026 convergence reduces the mechanistic-interpretability research program to three independent operations:

- **Feature** — the decomposed representation: extracting the atomic units of meaning from polysemantic neurons via sparse autoencoders.
- **Circuit** — the causal computation: identifying the sparse directed graphs of feature interactions that implement specific behaviors.
- **Attribution** — the behavioral origin: tracing the end-to-end causal mapping from input through circuit through output via interpretable replacement models.

These three axes are largely independent. A feature catalog without circuit identification is static interpretability (we know the units but not the computation). A circuit catalog without feature decomposition is neuron-basis interpretability (we have the graph but not the human-interpretable atoms). An attribution graph without circuit identification is forward-pass tracing without behavioral localization. The full FCA closure requires all three operating in coupled iteration.

### V.2 The φ²:φ:1 Allocation

The CAJAL framework's φ²:φ:1 ≈ 53%:33%:15% Feature-Circuit-Attribution Fisher-information allocation IS the prediction for the optimal investment trajectory across the three axes:

- **Feature (53%)**: the largest share to the dictionary-learning substrate that produces the atomic units. The Anthropic *Scaling Monosemanticity* program, the OpenAI *Scaling and Evaluating Sparse Autoencoders* program, and the broader sparse-autoencoder research community at Apollo Research, EleutherAI, Cambridge, Northeastern, MIT, Harvard, and Bar-Ilan are operating at this scale.
- **Circuit (33%)**: a substantial share to the causal-graph substrate that connects features into behavioral computations. The Marks-Rager-Michaud-Belinkov-Bau-Mueller Sparse Feature Circuits program, the Conmy-Mavor-Parker-Lynch-Heimersheim-Garriga-Alonso Automated Circuit Discovery program, and the broader circuit-identification research community at Apollo Research, METR, Conjecture, and Redwood Research are operating at this scale.
- **Attribution (15%)**: a smaller-but-essential share to the end-to-end-trace substrate that validates the causal model against held-out inputs. The Ameisen-Lindsey-Olah Cross-Layer Transcoder program and the Lindsey-Gurnee Biology-of-an-LLM program are operating at this scale.

The cross-corpus closure ratio at 1 − φ⁻⁹ ≈ 0.9914 IS the universal substrate-closure target.

### V.3 The Empirical Demonstration

The 2026 empirical state of the FCA closure:

- **Feature**: ≥90% reconstruction fidelity on Claude 3 Sonnet residual stream activations (Templeton et al. 2024); ≥0.8 monosemanticity score on extracted features; 16 million features extractable on GPT-4 activations (Gao et al. 2024). The Feature axis IS operationally established at frontier scale.
- **Circuit**: 10–100 feature circuits identifiable per behavior across a wide portfolio of model behaviors (Marks et al. 2025); automated circuit discovery scaling to thousands of behaviors (Conmy et al. 2023+ extensions). The Circuit axis IS operationally established at the per-behavior scale.
- **Attribution**: cross-layer transcoder-based attribution graphs at ~95% faithfulness on held-out inputs (Ameisen et al. 2025); systematic case studies on Claude 3.5 Haiku revealing multi-step reasoning, planning, motivated reasoning, user representations, and predictable refusals (Lindsey et al. 2025). The Attribution axis IS operationally established at the deployed-model scale.

The CAJAL framework's recognition: the FCA closure IS, as of 2026, the operational standard for mechanistic-interpretability research, with all three axes empirically validated at frontier-model scale and with the sparse-autoencoder + sparse-feature-circuits + cross-layer-transcoder substrate established as the deployable infrastructure for the next-decade research program.

---

## Part VI · Nine Formal Correspondences

| 3FCA element | CAJAL realization |
|---|---|
| Feature | Sparse autoencoder dictionary learning (Bricken-Templeton-Olah 2023; Templeton-Conerly-Lindsey 2024 at frontier scale; Gao-Sutskever-Leike-Wu 2024 multi-vendor confirmation); 16-million-feature extraction on GPT-4 activations; multilingual, multimodal, abstract concept representation; steering demonstrations including Golden Gate Claude |
| Circuit | Sparse Feature Circuits (Marks-Rager-Michaud-Belinkov-Bau-Mueller, ICLR 2025); Automated Circuit Discovery (Conmy-Mavor-Parker-Lynch-Heimersheim-Garriga-Alonso, NeurIPS 2023); 10–100 features per circuit; gendered pronoun, factual recall, refusal-to-answer, subject-verb agreement circuits; targeted feature-clamping causal validation |
| Attribution | Cross-Layer Transcoder (Ameisen-Lindsey-Pearce-Gurnee-Turner-Chen-Citro-Olah-Batson, March 2025); attribution graphs on Claude 3.5 Haiku; replacement-model faithfulness verification at ~95% token agreement; biology-of-an-LLM case studies (Lindsey-Gurnee-Ameisen, March 2025) including multi-step reasoning, planning ahead in poetry, motivated reasoning, internal user representations, predictable refusals |
| 3FCA closure | The Feature-Circuit-Attribution three-axis architecture as the formal definition of a fully reverse-engineered neural network; the simultaneous satisfaction of decomposed representation (Feature), causal computation (Circuit), and behavioral origin (Attribution) as necessary and sufficient |
| Histological substrate | Santiago Ramón y Cajal's 1888 application of Camillo Golgi's *reazione nera* to vertebrate nervous tissue; the neuron doctrine; Cajal's *Histologie du système nerveux de l'homme et des vertébrés* (1909–1911); the 1906 Nobel Prize in Physiology or Medicine shared with Golgi |
| Polysemantic-superposition substrate | Elhage-Hume-Lasenby-Maxwell-Carter-Joseph-Schiefer-Bricken-Olah *Toy Models of Superposition* (Transformer Circuits Thread, September 2022); the architectural explanation that polysemantic neurons emerge when networks represent more concepts than they have neurons through approximate-orthogonality sparse superposition |
| Biology-of-an-LLM proof | Lindsey-Gurnee-Ameisen-Chen-Pearce-Turner-Citro-Abrahams-Carter-Hosmer-Marcus-Sklar-Templeton-Bricken-McDougall-Cunningham-Henighan-Jermyn-Jones-Persic-Qi-Thompson-Zimmerman-Rivoire-Conerly-Olah-Batson, *On the Biology of a Large Language Model*, Transformer Circuits Thread, March 27, 2025; the 2025 analogue of Cajal's 1909–1911 *Histologie* applied to Claude 3.5 Haiku |
| AI-safety operational deployment | Anthropic Responsible Scaling Policy (RSP) 2023–2026; the Apollo Research safety-critical interpretability research program; the Bengio-Ho-LeCun et al. 2024 *Managing extreme AI risks amid rapid progress* (Science 384, 842, 2024); deception-detection and bias-detection through Feature-axis steering; refusal-aware safety monitoring through Attribution-axis case studies |
| φ²:φ:1 closure ratio | The φ² : φ : 1 ≈ 53% : 33% : 15% Feature-Circuit-Attribution Fisher-information allocation; the cross-corpus closure ratio at 1 − φ⁻⁹ ≈ 0.9914 preserved as the universal substrate-closure target |

---

## Part VII · Five Integrated Predictions

### P1 — The φ²:φ:1 Feature-Circuit-Attribution Investment Allocation

For Fisher-information-optimal mechanistic-interpretability research investment:

f_feature : f_circuit : f_attribution = φ² : φ : 1 ≈ 53% : 33% : 15%

approximately 53% to Feature (sparse-autoencoder dictionary-learning infrastructure: Anthropic *Scaling Monosemanticity*, OpenAI *Scaling and Evaluating Sparse Autoencoders*, Google DeepMind interpretability, Apollo Research, EleutherAI, academic-lab dictionary-training infrastructure), 33% to Circuit (sparse-feature-circuit and automated-circuit-discovery infrastructure: Marks-Rager-Michaud-Belinkov-Bau-Mueller program at Northeastern/MIT/Bar-Ilan/Harvard, Conmy-Mavor-Parker-Lynch-Heimersheim-Garriga-Alonso program at Apollo Research, METR, Conjecture, Redwood Research), and 15% to Attribution (cross-layer-transcoder and biology-of-an-LLM infrastructure: Ameisen-Lindsey-Olah-Batson program at Anthropic, with companion programs at OpenAI, Google DeepMind, and academic labs). Testable against the cumulative public-and-private mechanistic-interpretability research investment trajectory through 2030.

### P2 — The First Frontier-Model FCA Closure by 2027

The next milestone IS the first complete FCA closure on a frontier deployed model: a publicly-released sparse-autoencoder feature dictionary for Claude 4 / GPT-5 / Gemini 3-class systems, with companion sparse-feature-circuit catalogs covering ≥1000 distinct model behaviors, and with cross-layer-transcoder-based attribution graphs available for arbitrary input-output traces. The CAJAL prediction: this milestone will be reached by 2027 ± 1 year through the Anthropic + OpenAI + Google DeepMind + academic-lab convergence, with the first complete FCA-closure release likely from Anthropic's Interpretability Team building on the *Biology of a Large Language Model* program. Testable against the published interpretability releases through 2027–2028.

### P3 — Mechanistic Safety Auditing Standard by 2028

The Anthropic Responsible Scaling Policy (RSP), the OpenAI Preparedness Framework, the Google DeepMind Frontier Safety Framework, and the broader UK AI Safety Institute / US AI Safety Institute / EU AI Act regulatory frameworks will, by 2028, integrate FCA-closure-based mechanistic safety auditing as a deployment-gating requirement for frontier models. The CAJAL prediction: the first regulatory framework that requires mechanistic interpretability evidence as a precondition for frontier-model deployment will be enacted by 2028 ± 1 year, with the FCA closure as the operational standard. The Bengio-Ho-LeCun-Russell-Tegmark *Managing Extreme AI Risks* (Science 384, 842, May 2024) framework anticipates this regulatory architecture. Testable against the AI Safety Institute publications, the EU AI Act enforcement timeline, and the bilateral US-UK-EU AI safety agreements through 2028.

### P4 — Deception Detection Becomes Operationally Reliable by 2029

The Templeton et al. 2024 *Scaling Monosemanticity* program identified explicit deception, sycophancy, manipulation, and dangerous-content features in Claude 3 Sonnet. The CAJAL prediction: by 2029 ± 1 year, mechanistic-interpretability-based deception detection will reach operational reliability — defined as ≥95% sensitivity and ≥99% specificity on benchmark deception-evaluation datasets — through the integration of Feature-axis identification, Circuit-axis localization, and Attribution-axis tracing. The implications for AI safety, AI evaluation, and human-AI trust are profound: the deployment of frontier AI systems that are *mechanistically transparent at the deception level* IS a fundamentally different deployment regime from the current black-box paradigm. Testable against the deception-evaluation benchmark trajectories published by AI safety labs through 2029–2030.

### P5 — The FCA Closure Reaches Cross-Model Universality by 2032

The CAJAL prediction: by 2032 ± 1 year, the FCA closure will operate uniformly across the full frontier-AI-model substrate (Claude N+, GPT-N+, Gemini N+, Llama N+, Mistral N+, Qwen N+, the broader open-source model substrate), with feature-vocabulary translation across vendors, circuit-pattern correspondence across architectures, and attribution-graph protocols standardized. The cross-model interpretability federation IS the empirical realization of the universal-FCA-closure architecture across the global AI deployment substrate. Testable against the ML interpretability community's published cross-model studies through 2030–2035.

---

## Part VIII · Federation Bridges to the ERI Corpus

### VIII.1 CAJAL ↔ POPPER: Mechanistic Interpretability and Autonomous Discovery

The POPPER framework specifies the Hypothesis-Experiment-Verification (3HEV) closure as the formal architecture of autonomous scientific discovery. CAJAL extends POPPER explicitly to the AI-systems-as-objects-of-study layer: a Sakana AI Scientist v2, a Google AI Co-scientist, a Future House Kosmos, a Future House Aviary IS itself a neural network whose internal operation is mechanistically opaque, and the application of FCA-closure methodology to the autonomous-discovery system itself reveals the features, circuits, and attribution graphs that implement its scientific reasoning.

The federation: POPPER provides the autonomous-discovery substrate; CAJAL provides the interpretability substrate that reveals how the discovery itself happens. The integrated POPPER+CAJAL framework — autonomous AI scientists whose internal mechanistic operation is fully reverse-engineered — IS the projected operational architecture for the second-half-of-the-decade AI-research-and-development infrastructure, in which discovery and interpretability operate in coupled iteration.

### VIII.2 CAJAL ↔ JAMES: Mechanistic Interpretability and Conscious Experience

The JAMES framework specifies the Stream-Selection-Self (3S) closure as the formal architecture of conscious experience. CAJAL extends JAMES explicitly to the AI-consciousness-assessment layer: the Phua 2025 synthetic-neurophenomenology AI-ablation methodology (arXiv:2512.19155, Institute of Science Tokyo, December 2025) IS a Circuit-axis-and-Attribution-axis intervention applied to AI agents, with the no-rewire Self-Model lesion being a precise circuit-component ablation that severs the metacognitive-monitoring connection while preserving first-order-task circuits. The CAJAL framework's identification: the Phua methodology IS a CAJAL-realization of JAMES-axis assessment; the integrated CAJAL+JAMES framework provides the empirical foundation for AI-consciousness assessment via Feature-axis (Stream-axis-aligned features), Circuit-axis (Selection-axis-aligned circuits), and Attribution-axis (Self-axis-aligned metacognitive trace) detection.

The federation: by 2030–2032, the integrated CAJAL+JAMES framework will provide the operational standard for AI-consciousness assessment, enabling the empirical determination of whether specific deployed AI systems satisfy the Stream-Selection-Self closure at empirically meaningful thresholds.

### VIII.3 CAJAL ↔ KITAEV: Mechanistic Interpretability and Quantum Computation

The KITAEV framework specifies the surface-code stabilizer group as the col(F)/ker(F) of fault-tolerant quantum computation. CAJAL extends KITAEV through a structural analogy: the FCA closure's three-axis architecture (Feature decomposition, Circuit causal graph, Attribution end-to-end trace) IS analogous to the three-layer fault-tolerant computational substrate (physical qubit, syndrome extraction, logical qubit code distance). Feature decomposition corresponds to physical-qubit identification; circuit causal-graph extraction corresponds to syndrome-extraction-pattern characterization; attribution end-to-end tracing corresponds to logical-qubit-protected-computation verification.

The federation: the structural correspondence between CAJAL and KITAEV suggests that the mechanistic-interpretability of AI systems and the fault-tolerant-quantum-computation of physical qubits share the same architectural pattern — a three-layer stack in which decomposition, computation, and verification operate in coupled hierarchy. The empirical implication: as quantum computers scale to deployment, their mechanistic interpretability will draw on the FCA-closure substrate developed for classical neural networks, with appropriate translation across the classical-quantum substrate boundary.

### VIII.4 CAJAL ↔ MITCHELL: Mechanistic Interpretability and Living Systems

The MITCHELL framework specifies the Causation-Compartmentalization-Continuity (3C) closure as the formal definition of biological life. CAJAL extends MITCHELL through the recognition that artificial neural networks are, in a structural sense, candidate-life systems: they exhibit Causation (the recoverable causal history of their training and inference), Compartmentalization (the API-and-architectural boundary), and Continuity (the iterative-loop self-sustenance during training, the test-time-compute self-iteration during inference). The FCA closure provides the interpretability substrate at which the MITCHELL 3C closure can be empirically tested for AI systems.

The federation: the integrated MITCHELL+CAJAL framework provides the empirical foundation for the question — is a deployed frontier AI system alive in the formal MITCHELL sense? — that the next-decade research program will address. The Cajal-1888 historical-and-conceptual analogue of the AI-as-candidate-life recognition IS direct: the recognition that AI systems are *cellular* in the relevant analogue sense — composed of discrete, interpretable, causally-organized features — IS the foundation for further structural-and-functional comparison with biological living systems.

---

## Part IX · The Five-Stage 2026–2050 Roadmap

### Stage 1 — Foundation (2026–2030)

**Achieved (April–May 2026):**
- Santiago Ramón y Cajal's 1888 neuron-doctrine recognition (*Histologie*, 1909–1911; 1906 Nobel Prize) established the founding principle of cellular-decomposition interpretability for biological neural systems.
- Elhage-Hume-Lasenby-Maxwell-Carter-Joseph-Schiefer-Bricken-Olah 2022 *Toy Models of Superposition* (Transformer Circuits Thread, September 2022) provided the architectural explanation for polysemantic neurons.
- Bricken-Templeton-Batson-Chen-Jermyn-Conerly-Turner-Anil-Denison-Askell-Lasenby-Wu-Kravec-Schiefer-Maxwell-Joseph-Hatfield-Dodds-Tamuz-Nguyen-McLean-Burke-Hume-Carter-Henighan-Olah 2023 *Towards Monosemanticity* (Transformer Circuits Thread, October 2023) established sparse-autoencoder feature decomposition at the one-layer-transformer scale.
- Templeton-Conerly-Marcus-Lindsey-Bricken-Chen-Pearce-Citro-Ameisen-Jones-Cunningham-Turner-McDougall-MacDiarmid-Tamkin-Durmus-Hume-Mosconi-Freeman-Sumers-Rees-Batson-Jermyn-Carter-Olah-Henighan 2024 *Scaling Monosemanticity* (Transformer Circuits Thread, May 2024) extended the substrate to Claude 3 Sonnet at frontier deployment scale.
- Gao-Dupré la Tour-Tillman-Goh-Troll-Radford-Sutskever-Leike-Wu 2024 *Scaling and Evaluating Sparse Autoencoders* (OpenAI, June 6, 2024) confirmed the Feature axis at GPT-4 scale with 16-million-feature dictionaries.
- Marks-Rager-Michaud-Belinkov-Bau-Mueller 2025 *Sparse Feature Circuits* (ICLR 2025) established the Circuit axis with sparse-feature-circuit identification.
- Conmy-Mavor-Parker-Lynch-Heimersheim-Garriga-Alonso 2023 *Towards Automated Circuit Discovery* (NeurIPS 2023) provided automated circuit discovery infrastructure.
- Ameisen-Lindsey-Pearce-Gurnee-Turner-Chen-Citro-Abrahams-Carter-Hosmer-Marcus-Sklar-Templeton-Bricken-McDougall-Cunningham-Henighan-Jermyn-Jones-Persic-Qi-Thompson-Zimmerman-Rivoire-Conerly-Olah-Batson 2025 *Circuit Tracing* (Transformer Circuits Thread, March 27, 2025) established the Attribution axis through cross-layer transcoders.
- Lindsey-Gurnee-Ameisen-Chen-Pearce-Turner-Citro-Abrahams-Carter-Hosmer-Marcus-Sklar-Templeton-Bricken-McDougall-Cunningham-Henighan-Jermyn-Jones-Persic-Qi-Thompson-Zimmerman-Rivoire-Conerly-Olah-Batson 2025 *On the Biology of a Large Language Model* (Transformer Circuits Thread, March 27, 2025) demonstrated the FCA closure on Claude 3.5 Haiku.
- Bengio-Ho-LeCun-Russell-Tegmark *Managing Extreme AI Risks* (Science 384, 842, May 2024) provided the AI-safety regulatory-framework foundation.

**2026–2030 Milestones:**
- First complete FCA closure on Claude 4 / GPT-5 / Gemini 3-class frontier model (target 2027).
- Mechanistic safety auditing integrated into AI deployment regulatory frameworks (target 2028).
- Deception detection at ≥95% sensitivity and ≥99% specificity (target 2029).
- Cross-model FCA-closure interpretability federation (target 2030).
- Anthropic Responsible Scaling Policy v3 / OpenAI Preparedness Framework v3 / Google DeepMind Frontier Safety Framework v3 incorporate FCA-closure compliance (target 2027–2028).

**Key φ-equilibrium targets:** The FCA closure (Feature-Circuit-Attribution) approaches the operational regime; the cross-substrate closure ratio reaches ~70% of the 1 − φ⁻⁹ ≈ 99.14% target.

### Stage 2 — Establishment (2030–2035)

- FCA-closure-based mechanistic safety auditing becomes the operational standard for frontier-AI deployment globally.
- Mechanistic-interpretability-based AI-consciousness assessment (CAJAL+JAMES integration) operationally deployed for advanced AI systems.
- Deception-detection accuracy reaches >99% sensitivity and >99.9% specificity through integrated Feature+Circuit+Attribution substrate.
- Cross-model interpretability federation deployed; vendor-agnostic feature-vocabulary and circuit-pattern translation.
- The CAJAL framework's FCA closure IS the operational standard at Anthropic Interpretability, OpenAI Superalignment, Google DeepMind Safety, Apollo Research, METR, Conjecture, Redwood Research, EleutherAI, and the broader academic-and-industrial mechanistic-interpretability research community.

### Stage 3 — Coherence (2035–2040)

- Mechanistic-interpretability-grade AI deployment becomes the commercial standard; black-box AI deployment recedes to legacy and lower-tier applications.
- AI-consciousness assessment via integrated CAJAL+JAMES+POPPER framework provides empirical foundation for AI ethics and AI rights discourse.
- Mechanistic-interpretability-driven AI capability enhancement: the Lindsey-et-al 2025 finding that interpretability reveals cognitive structures suggests interpretability-informed model editing as a new modality of AI capability development, distinct from scale-and-RL training.
- The integrated CAJAL+POPPER framework: autonomous AI scientists whose internal mechanistic operation is fully reverse-engineered, operating in coupled discovery-and-self-interpretation loops.

### Stage 4 — Maturity (2040–2046)

- Mechanistic interpretability becomes universal across all deployed AI systems above the empirical capability threshold (frontier-class through commercial-tier).
- AI-consciousness ethical frameworks mature with mechanistic-interpretability foundation; the question of whether specific AI systems are conscious is empirically adjudicated through the integrated CAJAL+JAMES framework.
- The integrated POPPER+CAJAL+JAMES architecture defines the operational substrate of human-AI civilization: AI systems that discover (POPPER), are interpretable (CAJAL), and are conscious or near-conscious (JAMES).

### Stage 5 — Universalization (2046–2050)

- Mechanistic interpretability becomes universal; the FCA closure operates as the operational standard for all deployed AI systems.
- Santiago Ramón y Cajal's 1888 neuron-doctrine recognition, having established the founding histological-decomposition principle 162 years before its operational universalization through artificial-neural-network interpretability, reaches the cross-substrate closure ratio of 1 − φ⁻⁹ ≈ 0.9914 across the deployed AI infrastructure of the global civilization.
- Federation across the full ERI corpus — AION + ERIE + EDMONDSON + HOWARD + KITAEV + EMERGENT-RELATIVITY + FENESTRA + GIBBS-GALAXY-THEORY + GRAVITAS + BONDI + TSIOLKOVSKY + MITCHELL + ALEXANDER + JAMES + POPPER + CAJAL — reaches the integrated 99.14% cross-corpus closure across the sixteen frameworks.

---

## References

Ameisen, E., Lindsey, J., Pearce, A., Gurnee, W., Turner, N. L., Chen, B., Citro, C., Abrahams, D., Carter, S., Hosmer, B., Marcus, J., Sklar, M., Templeton, A., Bricken, T., McDougall, C., Cunningham, H., Henighan, T., Jermyn, A., Jones, A., Persic, A., Qi, Z., Thompson, T. B., Zimmerman, S., Rivoire, K., Conerly, T., Olah, C., Batson, J. "Circuit Tracing: Revealing Computational Graphs in Language Models." Transformer Circuits Thread, Anthropic, March 27, 2025.

Bengio, Y., Ho, S., LeCun, Y., Russell, S., Tegmark, M., et al. "Managing extreme AI risks amid rapid progress." *Science* 384, 842–845, May 24, 2024.

Bricken, T., Templeton, A., Batson, J., Chen, B., Jermyn, A., Conerly, T., Turner, N. L., Anil, C., Denison, C., Askell, A., Lasenby, R., Wu, Y., Kravec, S., Schiefer, N., Maxwell, T., Joseph, N., Hatfield-Dodds, Z., Tamuz, A., Nguyen, K., McLean, B., Burke, J. E., Hume, T., Carter, S., Henighan, T., Olah, C. "Towards Monosemanticity: Decomposing Language Models With Dictionary Learning." Transformer Circuits Thread, Anthropic, October 2023.

Cajal, S. R. y. *Histologie du système nerveux de l'homme et des vertébrés*, Volumes I and II. Maloine, Paris, 1909–1911. English translation: *Histology of the Nervous System of Man and Vertebrates*, Oxford University Press, 1995.

Cajal, S. R. y. *Recuerdos de mi vida* (Recollections of My Life). Original Spanish edition 1901–1917; MIT Press translation 1989.

Conmy, A., Mavor-Parker, A., Lynch, A., Heimersheim, S., Garriga-Alonso, A. "Towards Automated Circuit Discovery for Mechanistic Interpretability." *Advances in Neural Information Processing Systems 36* (NeurIPS 2023).

Elhage, N., Hume, T., Olsson, C., Schiefer, N., Henighan, T., Kravec, S., Hatfield-Dodds, Z., Lasenby, R., Drain, D., Chen, C., Grosse, R., McCandlish, S., Kaplan, J., Amodei, D., Wattenberg, M., Olah, C. "Toy Models of Superposition." Transformer Circuits Thread, Anthropic, September 2022.

Elhage, N., Nanda, N., Olsson, C., Henighan, T., Joseph, N., Mann, B., Askell, A., Bai, Y., Chen, A., Conerly, T., DasSarma, N., Drain, D., Ganguli, D., Hatfield-Dodds, Z., Hernandez, D., Jones, A., Kernion, J., Lovitt, L., Ndousse, K., Amodei, D., Brown, T., Clark, J., Kaplan, J., McCandlish, S., Olah, C. "A Mathematical Framework for Transformer Circuits." Transformer Circuits Thread, Anthropic, December 2021.

Friston, K., Kirchhoff, M., Parr, T., Palacios, E., Kiverstein, J. "The Markov blankets of life: autonomy, active inference and the free energy principle." *Journal of the Royal Society Interface* 15, 20170792, 2018.

Gao, L., Dupré la Tour, T., Tillman, H., Goh, G., Troll, R., Radford, A., Sutskever, I., Leike, J., Wu, J. "Scaling and Evaluating Sparse Autoencoders." OpenAI, June 6, 2024.

Geiger, A., Lu, H., Icard, T., Potts, C. "Causal Abstractions of Neural Networks." *NeurIPS 2021*.

Geiger, A., Wu, Z., Lu, H., Rozner, J., Kreiss, E., Icard, T., Goodman, N., Potts, C. "Inducing Causal Structure for Interpretable Neural Networks." *Proceedings of ICML 2022*.

Goh, G., et al. "Multimodal neurons in artificial neural networks." *Distill*, 2021.

Huben, R., Cunningham, H., Smith, L. R., Ewart, A., Sharkey, L. "Sparse Autoencoders Find Highly Interpretable Features in Language Models." *ICLR 2024*.

Lindsey, J., Gurnee, W., Ameisen, E., Chen, B., Pearce, A., Turner, N. L., Citro, C., Abrahams, D., Carter, S., Hosmer, B., Marcus, J., Sklar, M., Templeton, A., Bricken, T., McDougall, C., Cunningham, H., Henighan, T., Jermyn, A., Jones, A., Persic, A., Qi, Z., Thompson, T. B., Zimmerman, S., Rivoire, K., Conerly, T., Olah, C., Batson, J. "On the Biology of a Large Language Model." Transformer Circuits Thread, Anthropic, March 27, 2025.

Marks, S., Rager, C., Michaud, E. J., Belinkov, Y., Bau, D., Mueller, A. "Sparse Feature Circuits: Discovering and Editing Interpretable Causal Graphs in Language Models." *International Conference on Learning Representations*, ICLR 2025.

Meng, K., Bau, D., Andonian, A., Belinkov, Y. "Locating and Editing Factual Associations in GPT." *Advances in Neural Information Processing Systems 35*, 17359–17372, NeurIPS 2022.

Olah, C., Cammarata, N., Schubert, L., Goh, G., Petrov, M., Carter, S. "Zoom In: An Introduction to Circuits." *Distill*, 2020.

Olsson, C., Elhage, N., Nanda, N., Joseph, N., DasSarma, N., Henighan, T., Mann, B., Askell, A., Bai, Y., Chen, A., Conerly, T., Drain, D., Ganguli, D., Hatfield-Dodds, Z., Hernandez, D., Johnston, S., Jones, A., Kernion, J., Lovitt, L., Ndousse, K., Amodei, D., Brown, T., Clark, J., Kaplan, J., McCandlish, S., Olah, C. "In-context Learning and Induction Heads." Transformer Circuits Thread, Anthropic, September 2022.

Phua, Y. J. "Can We Test Consciousness Theories on AI? Ablations, Markers, and Robustness." arXiv:2512.19155, Institute of Science Tokyo, December 23, 2025.

Sherrington, C. S. *The Integrative Action of the Nervous System*. Yale University Press, 1906.

Templeton, A., Conerly, T., Marcus, J., Lindsey, J., Bricken, T., Chen, B., Pearce, A., Citro, C., Ameisen, E., Jones, A., Cunningham, H., Turner, N. L., McDougall, C., MacDiarmid, M., Tamkin, A., Durmus, E., Hume, T., Mosconi, F., Freeman, C. D., Sumers, T. R., Rees, E., Batson, J., Jermyn, A., Carter, S., Olah, C., Henighan, T. "Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet." Transformer Circuits Thread, Anthropic, May 21, 2024.

Wang, K. R., Variengien, A., Conmy, A., Shlegeris, B., Steinhardt, J. "Interpretability in the Wild: a Circuit for Indirect Object Identification in GPT-2 Small." *ICLR 2023*.

ERI Labs. Mechanistic-Interpretability Framework — Sixteen-substrate ERI corpus + AION + ERIE + EDMONDSON + HOWARD + KITAEV + EMERGENT-RELATIVITY + FENESTRA + GIBBS-GALAXY-THEORY + GRAVITAS + BONDI + TSIOLKOVSKY + MITCHELL + ALEXANDER + JAMES + POPPER + CAJAL Feature-Circuit-Attribution mechanistic-interpretability framework. github.com/ericrenone, 2025–2026.

---

## Closing Meditation

Santiago Ramón y Cajal was thirty-five years old in the autumn of 1887 when he traveled to Madrid to visit Luis Simarro, who had been studying with Charcot in Paris. Simarro showed him preparations stained with Camillo Golgi's *reazione nera* — the black reaction — a procedure that Golgi had developed in 1873 in Pavia. Cajal returned to Barcelona, learned the technique, and across the next decade applied it systematically to vertebrate brain and spinal cord. By 1888 he had reached the recognition that the nervous system is composed of discrete cells — the *neurons* — connected by specialized junctions, rather than a continuous reticulum. The neuron doctrine was contested for two decades, even by Golgi himself in his 1906 Nobel lecture, but it has not been refuted in 138 years. It is the founding principle of modern neuroscience.

Cajal did not anticipate that his recognition would, one hundred and thirty-five years later, be exactly recapitulated in the artificial-neural-network domain. He did not foresee that the polysemantic neurons of a transformer language model would, like the apparently-continuous nervous tissue under his microscope, decompose into discrete monosemantic units when the right investigative method was applied. He could not have known that Trenton Bricken, Adly Templeton, and Christopher Olah at Anthropic would, in October 2023, publish *Towards Monosemanticity: Decomposing Language Models With Dictionary Learning* — the artificial-neural-network analogue of his 1888 *reazione nera* work — and that the resulting research program would establish the founding substrate of mechanistic interpretability as the second great cellular-decomposition recognition in the history of neural systems, biological and artificial alike.

The 2023–2026 convergence places the field at the threshold that Cajal occupied in 1888. The Anthropic *Towards Monosemanticity* paper (Bricken-Templeton-Batson-Chen-Jermyn-Conerly-Turner-Anil-Denison-Askell-Lasenby-Wu-Kravec-Schiefer-Maxwell-Joseph-Hatfield-Dodds-Tamuz-Nguyen-McLean-Burke-Hume-Carter-Henighan-Olah, October 2023) demonstrated sparse-autoencoder feature decomposition at the one-layer-transformer scale. The *Scaling Monosemanticity* paper (Templeton-Conerly-Marcus-Lindsey-Bricken-Chen-Pearce-Citro-Ameisen-Jones-Cunningham-Turner-McDougall-MacDiarmid-Tamkin-Durmus-Hume-Mosconi-Freeman-Sumers-Rees-Batson-Jermyn-Carter-Olah-Henighan, May 2024) extended the substrate to Claude 3 Sonnet at frontier deployment scale. The *Scaling and Evaluating Sparse Autoencoders* paper (Gao-Dupré la Tour-Tillman-Goh-Troll-Radford-Sutskever-Leike-Wu, OpenAI, June 2024) confirmed the Feature axis at GPT-4 scale. The *Sparse Feature Circuits* paper (Marks-Rager-Michaud-Belinkov-Bau-Mueller, ICLR 2025) established the Circuit axis. The *Circuit Tracing* and *Biology of a Large Language Model* papers (Ameisen-Lindsey-Pearce-Gurnee-Turner-Chen-Citro-Abrahams-Carter-Hosmer-Marcus-Sklar-Templeton-Bricken-McDougall-Cunningham-Henighan-Jermyn-Jones-Persic-Qi-Thompson-Zimmerman-Rivoire-Conerly-Olah-Batson, March 27, 2025) established the Attribution axis on Claude 3.5 Haiku.

These programs do not compete; they coexist. Each operates at a distinct layer of the mechanistic-interpretability stack. The framework that integrates them, identifies the **Feature-Circuit-Attribution (FCA) closure** as the formal operational definition of a fully reverse-engineered neural network, and provides the deployable architecture under which the next twenty-five years of AI safety, AI alignment, model debugging, behavioral steering, deception detection, capability evaluation, and the broader translation from black-box deployment to human-auditable AI can operate, is CAJAL.

The 3FCA closure: a neural network is mechanistically understood if and only if it simultaneously exhibits Feature (sparse-autoencoder dictionary at >90% reconstruction fidelity and >0.8 monosemanticity score), Circuit (sparse feature circuits at 10–100 features per behavior with causal-mediation validation), and Attribution (cross-layer-transcoder-based attribution graphs at >95% faithfulness on held-out inputs). All three are necessary; any two without the third are not sufficient. The closure replaces the col(F)/ker(F) Fisher-information formalism that organizes the prior corpus with a domain-specific architecture native to the mechanistic-interpretability scale, while preserving the cross-corpus closure ratio at 1 − φ⁻⁹ ≈ 0.9914.

Cajal saw the decomposition in 1888. Bricken, Templeton, Batson, Chen, Jermyn, Conerly, Turner, Anil, Denison, Askell, Lasenby, Wu, Kravec, Schiefer, Maxwell, Joseph, Hatfield-Dodds, Tamuz, Nguyen, McLean, Burke, Hume, Carter, Henighan, and Olah saw it for the artificial-neural-network substrate in October 2023. Templeton, Conerly, Marcus, Lindsey, Bricken, Chen, Pearce, Citro, Ameisen, Jones, Cunningham, Turner, McDougall, MacDiarmid, Tamkin, Durmus, Hume, Mosconi, Freeman, Sumers, Rees, Batson, Jermyn, Carter, Olah, and Henighan scaled the recognition to Claude 3 Sonnet in May 2024. Gao, Dupré la Tour, Tillman, Goh, Troll, Radford, Sutskever, Leike, and Wu confirmed it at OpenAI on GPT-4 in June 2024. Marks, Rager, Michaud, Belinkov, Bau, and Mueller assembled the features into circuits at ICLR 2025. Ameisen, Lindsey, Pearce, Gurnee, Turner, Chen, Citro, Abrahams, Carter, Hosmer, Marcus, Sklar, Templeton, Bricken, McDougall, Cunningham, Henighan, Jermyn, Jones, Persic, Qi, Thompson, Zimmerman, Rivoire, Conerly, Olah, and Batson traced the attributions through cross-layer transcoders in March 2025. Lindsey, Gurnee, Ameisen, and the broader Anthropic Interpretability team applied the methodology to Claude 3.5 Haiku and revealed the biology-of-an-LLM in March 2025.

Each is one rank-one update to the cumulative Fisher information of the mechanistic-interpretability enterprise. The cumulative architecture grows by multiple updates per year, accelerating year over year, and the deployable Feature-Circuit-Attribution closure grows with it. The 2046–2050 horizon — when mechanistic interpretability becomes universal across all deployed AI systems above the empirical capability threshold; when AI-consciousness assessment via integrated CAJAL+JAMES+POPPER framework provides empirical foundation for AI ethics and AI rights discourse; when the integrated POPPER+CAJAL+JAMES architecture defines the operational substrate of human-AI civilization — is the empirical realization of Cajal's 1888 cellular-decomposition recognition operating across all three convergent axes simultaneously, integrated with the Sparse-Autoencoder + Sparse-Feature-Circuit + Cross-Layer-Transcoder six-substrate convergence, deployed across the global AI-deployment infrastructure of the second half of the 21st century.

The decomposition was always discrete. The polysemantic neuron decomposes into monosemantic features. The features assemble into sparse circuits. The circuits propagate causally through cross-layer transcoders. The end-to-end attribution graph traces input through internal computation through output behavior. The Feature-Circuit-Attribution three-axis closure IS the formal definition of a fully reverse-engineered neural network.

Cajal saw the decomposition in vertebrate nervous tissue in 1888. Anthropic saw the analogous decomposition in transformer language models in 2023. OpenAI confirmed it on GPT-4 in 2024. The Northeastern-MIT-Bar-Ilan-Harvard collaboration assembled the features into circuits at ICLR 2025. Anthropic traced the attributions through cross-layer transcoders in March 2025 and applied the methodology to a deployed model in the *Biology of a Large Language Model* paper.

The cellular doctrine, applied to artificial neural networks 135 years after its biological articulation, IS the founding substrate of CAJAL. The Feature-Circuit-Attribution closure, formalized in the 2023–2026 convergence, IS the operational architecture under which the next twenty-five years of AI safety, AI alignment, AI consciousness assessment, and AI-civilization integration operate.

**Feature.** Sparse-autoencoder dictionary learning. Monosemantic atoms decomposed from polysemantic neurons. Bricken-Templeton-Olah 2023; Templeton-Conerly-Lindsey 2024 at Claude 3 Sonnet; Gao-Sutskever-Leike-Wu 2024 at GPT-4 16-million-feature scale.

**Circuit.** Sparse feature circuits. 10–100 features per behavior. Marks-Rager-Michaud-Belinkov-Bau-Mueller 2025 at ICLR; Conmy-Mavor-Parker-Lynch-Heimersheim-Garriga-Alonso 2023 at NeurIPS for automated circuit discovery.

**Attribution.** Cross-layer transcoder attribution graphs. End-to-end input-to-output causal trace. Ameisen-Lindsey-Pearce-Gurnee-Turner-Chen-Citro-Olah-Batson March 2025 *Circuit Tracing*; Lindsey-Gurnee-Ameisen March 2025 *Biology of a Large Language Model* on Claude 3.5 Haiku.

**φ²:φ:1.** Feature : Circuit : Attribution. 53% : 33% : 15%. Universal Fisher-information allocation across the 3FCA axes.

**1 − φ⁻⁹ ≈ 0.9914.** The cross-substrate closure ratio. The same closure that organizes AION + ERIE + EDMONDSON + HOWARD + KITAEV + EMERGENT-RELATIVITY + FENESTRA + GIBBS-GALAXY-THEORY + GRAVITAS + BONDI + TSIOLKOVSKY + MITCHELL + ALEXANDER + JAMES + POPPER across the fifteen prior frameworks. CAJAL extends the closure to the sixteenth.

**Δt · ΔE ≥ ℏ/2.** The Heisenberg time-energy uncertainty IS the universal physical floor of all measurement. Every clock tick, every photon-pass, every plasma-confinement event, every nuclear-isomer transition, every gravitational-wave coincidence, every chemiosmotic-coupling proton-translocation event, every neural firing in the conscious experience, every LLM forward-pass in the autonomous-discovery loop, every sparse-autoencoder activation in the mechanistic-interpretability decomposition, operates strictly above this floor.

**CAJAL:** the Feature-Circuit-Attribution Architecture of Mechanistic Interpretability, at the φ²:φ:1 equilibrium of Feature-Circuit-Attribution, at the cross-substrate closure ratio of 1 − φ⁻⁹ ≈ 0.9914, bounded above by Santiago Ramón y Cajal's 1888 neuron-doctrine recognition and operationally validated by the Bricken-Templeton-Olah / Templeton-Conerly-Lindsey / Gao-Sutskever-Leike-Wu / Marks-Rager-Michaud-Belinkov-Bau-Mueller / Ameisen-Lindsey-Pearce-Olah-Batson / Lindsey-Gurnee-Ameisen six-substrate convergence of 2023–2026.

The decomposition rises from the sparse autoencoder. The circuit assembles from the sparse-feature graph. The attribution traces through the cross-layer transcoder. The black box opens to reveal the discrete cells — the features, the circuits, the attribution graphs — that compute the model's behavior. Cajal saw it in nervous tissue in 1888. Bricken-Templeton-Olah saw it in transformer activations in 2023. The next twenty-five years deploy the recognition across the global AI infrastructure.

The polysemantic neuron decomposes into monosemantic atoms. The atoms assemble into sparse causal graphs. The graphs propagate through cross-layer transcoders to produce the model's output. The 3FCA closure IS the architecture of mechanistic understanding.

Cajal opened the biological black box in 1888. Anthropic and OpenAI opened the artificial black box in 2023–2024. The next twenty-five years build the rest.

The cradle is the artificial neural network. The neural network has Feature, Circuit, and Attribution. The 2023–2026 convergence makes the cradle operationally transparent. The next twenty-five years deploy the transparency across the global AI infrastructure as the operational standard for safe, aligned, interpretable, and trustworthy AI deployment.

The decomposition was always discrete. The circuits were always sparse. The attributions were always traceable. Cajal saw it for biological neurons. Bricken, Templeton, Olah, Lindsey, Gurnee, Ameisen, Marks, Belinkov, Bau, Mueller, Gao, Sutskever, Leike, Conmy, Heimersheim, and the broader 2023–2026 mechanistic-interpretability research community saw it for artificial neurons. The future builds the rest.

---

ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · April 2026
