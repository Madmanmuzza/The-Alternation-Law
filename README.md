# The-Alternation-Law
A Minimal Falsifiable Test of Observer Dependent Quantum Measurement
\documentclass[11pt,a4paper]{article}

\usepackage[margin=1in]{geometry}
\usepackage{amsmath,amssymb,amsthm}
\usepackage{mathtools}
\usepackage{siunitx}
\usepackage{hyperref}
\hypersetup{colorlinks=true,linkcolor=black,citecolor=black,urlcolor=blue}

\title{\vspace{-0.5em}The Alternation Law:\\
A Minimal, Falsifiable Test of Observer-Dependent Quantum Measurement}
\author{Daniel J.\ Murray \thanks{Independent researcher. Email: \texttt{madmanmuzza15@gmail.com}}}
\date{\today}

\begin{document}
\maketitle

\begin{abstract}
We propose and preregister a precise, falsifiable law for observer-dependent effects in binary quantum readouts. Let \(X_t\in\{0,1\}\) be a time-ordered outcome stream. Define the alternation bias
\(
\delta := \Pr[X_t\neq X_{t-1}] - \Pr[X_t=X_{t-1}]\in[-1,1].
\)
We predict a linear attention–response relation
\[
\boxed{\;\Delta\delta \;=\; 2\,\alpha_0\,\kappa\,\Phi\;}
\]
where \(\Delta\delta\) is excess alternation beyond device baseline, \(\alpha_0\) is a device transfer factor (units: \(\mathrm{s/bit}\)), \(\kappa\) is a dimensionless universal coupling, and \(\Phi\) is an operational attention rate (e.g.\ bits/s). Key falsifiers: (i) full automation \(\Phi{=}0\) must yield \(\Delta\delta\approx 0\); (ii) anesthesia/sedation must suppress the slope; (iii) electromagnetic playback of recorded EEG must not reproduce the effect; (iv) device–independence after \(\alpha_0\) calibration. We outline a \$300, 4–month protocol with pre-registered analysis, open data, and adversarial controls. A positive result would establish new physics in a tightly circumscribed, replication-friendly domain. A negative result would place meaningful bounds on \(\kappa\).
\end{abstract}

\section{Statement of the Law (Minimal Spine)}
\label{sec:law}

Let \(X_t\in\{0,1\}\) denote successive binary outcomes (e.g.\ thresholded detector events). Define
\begin{equation}
\delta \;:=\; \Pr[X_t\neq X_{t-1}] - \Pr[X_t=X_{t-1}] \;\in [-1,1].
\end{equation}
For a given experimental condition with operational attention intensity \(\Phi\), model
\begin{equation}
\delta(\Phi) \;=\; \delta_0 \;+\; 2\,\alpha_0\,\kappa\,\Phi \;+\; \varepsilon,
\quad \mathbb{E}[\varepsilon]=0.
\label{eq:model}
\end{equation}
\textbf{Units and bounds.} \(\delta\) is dimensionless. Take \(\Phi\) in bits/s (or a z-scored proxy). Then \(\alpha_0\) has units \(\mathrm{s/bit}\) and \(\kappa\) is dimensionless so that \(\Delta\delta=2\alpha_0\kappa\Phi\) is dimensionless. Constraint: \(|\delta|\le 1 \Rightarrow |2\alpha_0\kappa\Phi|\le 1-|\delta_0|\).

\medskip
\noindent\textbf{Immediate predictions (small-coupling regime).}
\begin{enumerate}
\item \emph{Zero-attention limit:} \(\Phi=0 \Rightarrow \Delta\delta=0\).
\item \emph{Linearity:} doubling \(\Phi\) doubles \(\Delta\delta\).
\item \emph{Device-independence:} after \(\alpha_0\) calibration, different detectors yield the same slope \(2\alpha_0\kappa\).
\end{enumerate}

\section{Operational Definitions and Estimators}
\label{sec:ops}

\paragraph{Alternation estimator.} From a length-\(N\) binary string \(x_1,\dots,x_N\),
\begin{equation}
\widehat{\delta} \;=\; \frac{\#(01)+\#(10)-\#(00)-\#(11)}{N-1}.
\end{equation}
Here \(\#(ab)\) counts adjacent pairs \((x_{t-1},x_t)=(a,b)\).

\paragraph{Attention \(\Phi\).} Primary: an operational attention rate (bits/s) estimated from EEG-derived complexity or information transfer (e.g.\ Lempel–Ziv complexity rate on selected channels, or a validated attention index mapped to an equivalent rate). Secondary: a behavioral attention score (e.g.\ oddball detection \(d'\)) z-scored and used as a covariate. The preregistration will fix the exact feature set and mapping.

\paragraph{Calibration \(\alpha_0\).} Device transfer factor absorbing detector-specific response. Determined in pre-experiment calibration sessions using standardized conditions (e.g.\ replay tests, channel swaps, rate-matching) without human modulation of \(\Phi\).

\section{Experimental Protocol (Low-Cost)}
\label{sec:proto}

\textbf{Hardware.} Two Geiger–M\"uller counters or SPAD modules; microcontroller for timestamped logging; consumer EEG headset capable of raw data export; shielded cabling; environmental sensors (temperature, EMI proxy).

\textbf{Conditions (within-subject, randomized blocks).}
\begin{enumerate}
\item \textbf{Automation (\(\Phi{=}0\))}: unattended, fully automated acquisition.
\item \textbf{Passive presence (low \(\Phi\))}: subject present, defocused gaze.
\item \textbf{Focused attention (high \(\Phi\))}: subject attends to live click/count and performs an oddball task to elevate \(\Phi\).
\item \textbf{Sham-biofeedback}: subject believes they modulate the stream; actual stream is replay (expect no slope).
\item \textbf{(Optional) Sedation/anesthesia}: medically supervised reduction of \(\Phi\) (expect slope \(\approx 0\)).
\end{enumerate}

\textbf{Data volume.} Target \(N\sim 10^8\) adjacent pairs per condition across sessions to accommodate temporal correlations; run dual detectors to parallelize.

\textbf{Blinding.} Analyst blinded to condition labels during primary analysis; automated pipelines with pre-registered code.

\section{Analysis Plan and Falsifiers}
\label{sec:analysis}

\paragraph{Primary model.} Regress session-level \(\widehat{\delta}\) on standardized \(\Phi\):
\begin{equation}
\widehat{\delta} \;=\; \beta_0 + \beta_1\,\Phi + \mathbf{c}^\top\!\boldsymbol{\gamma} + \varepsilon.
\end{equation}
One-sided test \(H_0:\beta_1=0\) vs \(H_1:\beta_1>0\) if a complementary-favoring direction is pre-specified; otherwise two-sided. Compute permutation \(p\)-values using circular time-shifts to break short-range dependence.

\paragraph{Controls.} (i) Time-shift nulls (\(\pm k\)); (ii) channel swap; (iii) device swap mid-run; (iv) rate-matched replay (EM playback); (v) environmental covariates.

\paragraph{Immediate falsifiers.}
\begin{enumerate}
\item \textbf{Automation shows effect:} nonzero \(\beta_1\) when \(\Phi{=}0\) (fail).
\item \textbf{Sham reproduces slope:} EM playback yields comparable \(\beta_1\) (fail).
\item \textbf{Sedation does not suppress:} near-baseline \(\Phi\) still yields nonzero slope (fail).
\item \textbf{Device non-universality:} calibrated slopes \(2\alpha_0\kappa\) disagree across detectors beyond error (fail).
\end{enumerate}

\paragraph{Power sketch.} Under i.i.d.\ pairs, \(\mathrm{SE}(\widehat{\delta})\approx (N-1)^{-1/2}\). To detect \(|\beta_1| \sim 10^{-3}\) at \(z\approx 5\), need \(N\sim (5/10^{-3})^2 \approx 2.5\times 10^7\) effective pairs per condition. Inflate by \(5{-}10\times\) for autocorrelation: \(N\sim 1{-}2.5\times 10^8\) is prudent.

\section{No-Signaling and Scope}
\label{sec:ns}
The law perturbs \emph{pair correlations} (alternation) without altering single-bit marginals at spacelike separation. All predictions concern local \(\delta\) conditioned on local \(\Phi\). The claim is narrow: a linear relation in binary readouts under well-specified lab conditions.

\section{(Clearly Labeled) Hypothesis C: Cosmic Accumulation}
\label{sec:cosmic}
\textbf{Not used in the analysis; included for completeness.} Define a cumulative ``baking'' functional over spacetime region \(R\):
\begin{equation}
\mathcal{B}(R) \;=\; \int_R 2\,\alpha_0\,\kappa\,\Phi(x)\, d\mu(x).
\end{equation}
\(\mathcal{B}(R)\) is a bookkeeping device for speculation that repeated observation biases could contribute to long-run stabilization of regularities. This section is explicitly \emph{hypothetical} and independent of the lab test of Eq.~\eqref{eq:model}.

\section{Preregistration Checklist (to be posted before data collection)}
\begin{itemize}
\item Fixed hypotheses, conditions, stopping rules, and exclusion criteria.
\item Fixed feature set and mapping used to compute \(\Phi\).
\item Fixed calibration protocol for \(\alpha_0\) and device cross-checks.
\item Fixed primary/secondary analyses, permutation scheme, and covariates.
\item Full code hash and commit IDs archived.
\end{itemize}

\section{Open Science Commitments}
All raw streams, preprocessing code, analysis scripts, and materials lists will be released regardless of outcome. Adversarial re-analysis is encouraged.

\section{Conclusions}
We present a minimal, high-precision test of a linear observer–measurement relation \(\Delta\delta = 2\alpha_0\kappa\Phi\). The protocol is inexpensive, falsifiable, and replication-friendly. A positive, control-confined slope would constitute new physics; a null result would place informative bounds on \(\kappa\) under explicit conditions.

\paragraph{Data and Code Availability} To be posted at time of preregistration and updated at publication.

\paragraph{Acknowledgments} Thanks to colleagues and critics for forcing a clean separation between testable claims and speculation.

\end{document}
