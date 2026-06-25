🔐 Enhanced Whale Optimization with Optimized LSTM for DDoS Threat Mitigation in Cybersecurity

A final-year engineering project that leverages the bio-inspired Whale Optimization Algorithm (WOA) to evolve an Optimized Bidirectional LSTM capable of detecting and classifying Distributed Denial-of-Service (DDoS) attacks in real time with high accuracy and low false-positive rates.

📑 Table of Contents


Project Overview
Problem Statement
Objectives
Proposed Methodology
System Architecture
Workflow Diagram
Dataset Description
Data Preprocessing Steps
Feature Selection and Engineering
Whale Optimization Algorithm (WOA)
LSTM Architecture and Working
Integration of WOA with LSTM
Model Training Process
Performance Evaluation Metrics
Comparative Analysis
Results and Discussion
Technologies Used
Installation Guide
Project Structure
How to Run the Project
Future Enhancements
Applications
Challenges Faced
Conclusion
References
Contributors
License
Acknowledgements



1. Project Overview

Distributed Denial-of-Service (DDoS) attacks are among the most disruptive and financially devastating threats in modern cybersecurity. They overwhelm target servers or networks by flooding them with illegitimate traffic, rendering legitimate users unable to access services. As network infrastructure becomes increasingly critical to business and government operations, detecting and mitigating DDoS attacks quickly and accurately has become a top priority.

This project presents EWOA-LSTM — an Enhanced Whale Optimization Algorithm integrated with an Optimized Long Short-Term Memory (LSTM) neural network — for multi-class DDoS attack detection. The model is trained and evaluated on the benchmark CIC-DDoS2019 dataset from the Canadian Institute for Cybersecurity.

The key innovation lies in using WOA as a metaheuristic feature selector, mimicking the bubble-net hunting strategy of humpback whales to identify the most statistically significant network traffic features. These selected features are then fed into a deep Bidirectional LSTM network, further tuned via Keras Tuner (RandomSearch), to accurately classify both benign traffic and multiple DDoS attack categories.

Baseline models — CNN and DNN — are also built, tuned, and evaluated to benchmark the performance of the proposed EWOA-LSTM system.


2. Problem Statement

The exponential growth of internet-connected devices and cloud-based services has increased the attack surface available to cybercriminals. DDoS attacks have evolved in sophistication and scale, often bypassing rule-based intrusion detection systems (IDS) that rely on static signatures. Traditional machine learning models suffer from:


High-dimensionality: Network traffic datasets contain hundreds of features, many of which are redundant or irrelevant, leading to poor generalization.
Class imbalance: Attack traffic categories are often disproportionately represented, leading to biased classifiers.
Temporal blindness: Feedforward networks fail to capture sequential patterns in time-series traffic flows, which are inherent in DDoS attack behaviour.
Manual feature engineering: Selecting relevant features from raw network logs is time-consuming and domain-knowledge-intensive.


There is therefore a pressing need for an automated, intelligent, and adaptive detection system that combines feature optimization with deep temporal modelling to accurately distinguish between benign traffic and diverse DDoS attack types in real time.


3. Objectives

#ObjectiveType1Load, clean, and preprocess the CIC-DDoS2019 dataset for model trainingPrimary2Implement the Whale Optimization Algorithm for automated feature selectionPrimary3Design and train a Bidirectional LSTM model optimized via Keras TunerPrimary4Compare EWOA-LSTM performance against CNN and DNN baseline modelsPrimary5Achieve > 94% classification accuracy on multi-class DDoS attack typesPrimary6Visualize feature importance, confusion matrices, and training historiesSecondary7Enable real-time traffic classification using the trained LSTM modelSecondary8Demonstrate the effectiveness of WOA-guided feature selectionSecondary


4. Proposed Methodology

The research follows a structured five-phase methodology:

Phase 1 — Data Acquisition & Preprocessing
The CIC-DDoS2019 dataset is loaded, inspected for null values, and cleaned. Categorical labels are encoded numerically. Features are normalized using MinMaxScaler, and an 80:20 train-test split is applied.

Phase 2 — Feature Selection via Enhanced WOA
A WOA-inspired feature selection mechanism uses a Random Forest's feature importance scores to guide the selection of the top 20 most discriminative features from the full feature space, reducing dimensionality while preserving predictive power.

Phase 3 — Model Development
Three independent deep learning architectures are built:


EWOA-LSTM: Multi-layer Bidirectional LSTM with BatchNormalization and Dropout
CNN: 1D Convolutional network with MaxPooling and Dense layers
DNN: Fully connected feedforward network


All three models are hyperparameter-tuned using Keras Tuner's RandomSearch strategy.

Phase 4 — Real-Time Detection Simulation
The trained LSTM model is used to predict attack types on unseen test samples, demonstrating deployment readiness.

Phase 5 — Visualization & Reporting
Training accuracy/loss curves, confusion matrices, feature importance plots, and comparative bar charts are generated for final analysis.


5. System Architecture

┌────────────────────────────────────────────────────────────────────────┐
│                      EWOA-LSTM DDoS Detection System                  │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  ┌─────────────┐    ┌──────────────────┐    ┌────────────────────┐   │
│  │ CIC-DDoS2019│───▶│ Data Preprocessing│───▶│  Label Encoding &  │   │
│  │   Dataset   │    │ (Null Removal,    │    │  MinMaxScaler      │   │
│  │  (.csv)     │    │  Deduplication)   │    │  Normalization     │   │
│  └─────────────┘    └──────────────────┘    └────────┬───────────┘   │
│                                                       │               │
│                       ┌───────────────────────────────▼─────────────┐ │
│                       │  Enhanced Whale Optimization Algorithm       │ │
│                       │  (Feature Importance via Random Forest)      │ │
│                       │  → Selects Top 20 Features                   │ │
│                       └───────────────────────────────┬─────────────┘ │
│                                                       │               │
│          ┌────────────────────────────────────────────▼───────────┐   │
│          │                 Model Training & Tuning                 │   │
│          │  ┌──────────────────┐  ┌──────────┐  ┌──────────────┐ │   │
│          │  │  Bidirectional   │  │   CNN    │  │     DNN      │ │   │
│          │  │  LSTM (EWOA)     │  │  Model   │  │    Model     │ │   │
│          │  │  256→128→64 units│  │ Conv1D×2 │  │  128→64→32  │ │   │
│          │  │  BatchNorm+Drop  │  │ MaxPool  │  │    Dense     │ │   │
│          │  └────────┬─────────┘  └────┬─────┘  └──────┬───────┘ │   │
│          └───────────┼─────────────────┼────────────────┼─────────┘   │
│                      │                 │                │             │
│          ┌───────────▼─────────────────▼────────────────▼─────────┐   │
│          │              Keras Tuner (RandomSearch)                  │   │
│          │          Hyperparameter Optimization — 5 Trials          │   │
│          └────────────────────────────┬────────────────────────────┘   │
│                                       │                               │
│          ┌────────────────────────────▼────────────────────────────┐   │
│          │                  Evaluation & Comparison                 │   │
│          │      Accuracy | Precision | Recall | F1 | Conf. Matrix   │   │
│          └────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────────────┘


6. Workflow Diagram

flowchart TD
    A([🗂️ Load CIC-DDoS2019 Dataset]) --> B[Check & Fill Missing Values]
    B --> C[Encode Categorical Labels]
    C --> D[Remove Single-Instance Classes]
    D --> E[80:20 Train-Test Split]
    E --> F[MinMaxScaler Normalization]

    F --> G{Enhanced WOA\nFeature Selection}
    G --> H[Random Forest Feature Importance]
    H --> I[Select Top 20 Features]

    I --> J{Model Development}

    J --> K[🧠 Bidirectional LSTM]
    J --> L[🔍 CNN Model]
    J --> M[⚡ DNN Model]

    K --> N[Keras Tuner RandomSearch\nLSTM Hyperparameters]
    L --> O[Keras Tuner RandomSearch\nCNN Hyperparameters]
    M --> P[Keras Tuner RandomSearch\nDNN Hyperparameters]

    N --> Q[Train Best LSTM\n30 Epochs | Batch 256]
    O --> R[Train Best CNN\n20 Epochs | Batch 32]
    P --> S[Train Best DNN\n20 Epochs | Batch 32]

    Q --> T{📊 Evaluation}
    R --> T
    S --> T

    T --> U[Accuracy / Precision\nRecall / F1-Score]
    T --> V[Confusion Matrix]
    T --> W[Feature Importance Plot]

    U --> X([📈 Comparative Analysis & Report])
    V --> X
    W --> X

    X --> Y([🚀 Real-Time DDoS Detection])


7. Dataset Description (CIC-DDoS2019)

The Canadian Institute for Cybersecurity DDoS 2019 (CIC-DDoS2019) dataset is a benchmark dataset specifically designed for evaluating DDoS detection systems.

Overview

PropertyDetailsSourceCanadian Institute for Cybersecurity (UNB)Year2019FormatCSV (network flow features)Traffic TypesBenign + 12 DDoS attack categoriesFeature Count88 network flow featuresTool UsedCICFlowMeter for traffic generation

Attack Categories Included

Attack TypeProtocolDescriptionLDAPTCP/UDPLightweight Directory Access Protocol amplificationMSSQLTCPMicrosoft SQL Server reflection amplificationNetBIOSUDPNetwork Basic Input/Output System amplificationSynTCPTCP SYN flood attackUDPUDPUDP packet floodingUDP-LagUDPLow-rate UDP delay-induced floodWebDDoSHTTPHTTP application-layer floodPortMapUDPPort mapping service amplificationNTPUDPNetwork Time Protocol amplificationDNSUDPDomain Name System amplificationTFTPUDPTrivial File Transfer Protocol amplificationBenign—Normal, non-malicious traffic

Key Features in Dataset

FeatureDescriptionFlow DurationDuration of the network flow in microsecondsTotal Fwd PacketsTotal packets sent in the forward directionTotal Backward PacketsTotal packets sent in the backward directionFlow Bytes/sTotal bytes per secondFlow Packets/sTotal packets per secondFwd Packet Length MaxMaximum length of forward packetsBwd Packet Length MeanAverage backward packet lengthFlow IAT MeanMean inter-arrival time of flow packetsSYN Flag CountNumber of SYN flags in the flowLabelTarget class (attack type or Benign)


8. Data Preprocessing Steps

Preprocessing is a critical phase to ensure data quality and model reliability.

pythonimport pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import MinMaxScaler, LabelEncoder

# Step 1: Load the dataset
df = pd.read_csv("/content/cicddos2019_dataset.csv")

# Step 2: Handle missing values
df.fillna(0, inplace=True)

# Step 3: Encode categorical labels to integers
df['Label'] = df['Label'].astype('category').cat.codes

# Step 4: Remove sparse/single-instance classes
df = df[df['Label'] != 0]

# Step 5: Separate features and target
X = df.drop(columns=['Label'])
y = df['Label']

# Step 6: Encode any remaining non-numeric feature columns
for col in X.select_dtypes(include=['object']).columns:
    X[col] = LabelEncoder().fit_transform(X[col])

# Step 7: Train-test split (80:20)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.20, random_state=42
)

# Step 8: Normalize using MinMaxScaler
scaler = MinMaxScaler()
X_train = scaler.fit_transform(X_train)
X_test  = scaler.transform(X_test)

print(f"Training set: {X_train.shape} | Test set: {X_test.shape}")

Preprocessing Pipeline Summary

#mermaid-rni-r10 { font-family: "Anthropic Sans", system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; font-size: 16px; fill: rgb(229, 229, 229); }
#mermaid-rni-r10 .edge-animation-slow { stroke-dashoffset: 900; animation: 50s linear 0s infinite normal none running dash; stroke-linecap: round; stroke-dasharray: 9, 5 !important; }
#mermaid-rni-r10 .edge-animation-fast { stroke-dashoffset: 900; animation: 20s linear 0s infinite normal none running dash; stroke-linecap: round; stroke-dasharray: 9, 5 !important; }
#mermaid-rni-r10 .error-icon { fill: rgb(204, 120, 92); }
#mermaid-rni-r10 .error-text { fill: rgb(51, 135, 163); stroke: rgb(51, 135, 163); }
#mermaid-rni-r10 .edge-thickness-normal { stroke-width: 1px; }
#mermaid-rni-r10 .edge-thickness-thick { stroke-width: 3.5px; }
#mermaid-rni-r10 .edge-pattern-solid { stroke-dasharray: 0; }
#mermaid-rni-r10 .edge-thickness-invisible { stroke-width: 0; fill: none; }
#mermaid-rni-r10 .edge-pattern-dashed { stroke-dasharray: 3; }
#mermaid-rni-r10 .edge-pattern-dotted { stroke-dasharray: 2; }
#mermaid-rni-r10 .marker { fill: rgb(161, 161, 161); stroke: rgb(161, 161, 161); }
#mermaid-rni-r10 .marker.cross { stroke: rgb(161, 161, 161); }
#mermaid-rni-r10 svg { font-family: "Anthropic Sans", system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; font-size: 16px; }
#mermaid-rni-r10 p { margin: 0px; }
#mermaid-rni-r10 .label { font-family: "Anthropic Sans", system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; color: rgb(229, 229, 229); }
#mermaid-rni-r10 .cluster-label text { fill: rgb(51, 135, 163); }
#mermaid-rni-r10 .cluster-label span { color: rgb(51, 135, 163); }
#mermaid-rni-r10 .cluster-label span p { background-color: transparent; }
#mermaid-rni-r10 .label text, #mermaid-rni-r10 span { fill: rgb(229, 229, 229); color: rgb(229, 229, 229); }
#mermaid-rni-r10 .node rect, #mermaid-rni-r10 .node circle, #mermaid-rni-r10 .node ellipse, #mermaid-rni-r10 .node polygon, #mermaid-rni-r10 .node path { fill: transparent; stroke: rgb(161, 161, 161); stroke-width: 1px; }
#mermaid-rni-r10 .rough-node .label text, #mermaid-rni-r10 .node .label text, #mermaid-rni-r10 .image-shape .label, #mermaid-rni-r10 .icon-shape .label { text-anchor: middle; }
#mermaid-rni-r10 .node .katex path { fill: rgb(0, 0, 0); stroke: rgb(0, 0, 0); stroke-width: 1px; }
#mermaid-rni-r10 .rough-node .label, #mermaid-rni-r10 .node .label, #mermaid-rni-r10 .image-shape .label, #mermaid-rni-r10 .icon-shape .label { text-align: center; }
#mermaid-rni-r10 .node.clickable { cursor: pointer; }
#mermaid-rni-r10 .root .anchor path { stroke-width: 0; stroke: rgb(161, 161, 161); fill: rgb(161, 161, 161) !important; }
#mermaid-rni-r10 .arrowheadPath { fill: rgb(11, 11, 11); }
#mermaid-rni-r10 .edgePath .path { stroke: rgb(161, 161, 161); stroke-width: 1px; }
#mermaid-rni-r10 .flowchart-link { stroke: rgb(161, 161, 161); fill: none; }
#mermaid-rni-r10 .edgeLabel { background-color: transparent; text-align: center; }
#mermaid-rni-r10 .edgeLabel p { background-color: transparent; }
#mermaid-rni-r10 .edgeLabel rect { opacity: 0.5; background-color: transparent; fill: transparent; }
#mermaid-rni-r10 .labelBkg { background-color: rgba(0, 0, 0, 0.5); }
#mermaid-rni-r10 .cluster rect { fill: rgb(204, 120, 92); stroke: rgb(138, 115, 107); stroke-width: 1px; }
#mermaid-rni-r10 .cluster text { fill: rgb(51, 135, 163); }
#mermaid-rni-r10 .cluster span { color: rgb(51, 135, 163); }
#mermaid-rni-r10 div.mermaidTooltip { position: absolute; text-align: center; max-width: 200px; padding: 2px; font-family: "Anthropic Sans", system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; font-size: 12px; background: rgb(204, 120, 92); border: 1px solid rgb(138, 115, 107); border-radius: 2px; pointer-events: none; z-index: 100; }
#mermaid-rni-r10 .flowchartTitleText { text-anchor: middle; font-size: 18px; fill: rgb(229, 229, 229); }
#mermaid-rni-r10 rect.text { fill: none; stroke-width: 0; }
#mermaid-rni-r10 .icon-shape, #mermaid-rni-r10 .image-shape { background-color: transparent; text-align: center; }
#mermaid-rni-r10 .icon-shape p, #mermaid-rni-r10 .image-shape p { background-color: transparent; padding: 2px; }
#mermaid-rni-r10 .icon-shape .label rect, #mermaid-rni-r10 .image-shape .label rect { opacity: 0.5; background-color: transparent; fill: transparent; }
#mermaid-rni-r10 .label-icon { display: inline-block; height: 1em; overflow: visible; vertical-align: -0.125em; }
#mermaid-rni-r10 .node .label-icon path { fill: currentcolor; stroke: revert; stroke-width: revert; }
#mermaid-rni-r10 .node .neo-node { stroke: rgb(161, 161, 161); }
#mermaid-rni-r10 [data-look="neo"].node rect, #mermaid-rni-r10 [data-look="neo"].cluster rect, #mermaid-rni-r10 [data-look="neo"].node polygon { stroke: url("#mermaid-rni-r10-gradient"); filter: drop-shadow(rgb(185, 185, 185) 1px 2px 2px); }
#mermaid-rni-r10 [data-look="neo"].node path { stroke: url("#mermaid-rni-r10-gradient"); stroke-width: 1px; }
#mermaid-rni-r10 [data-look="neo"].node .outer-path { filter: drop-shadow(rgb(185, 185, 185) 1px 2px 2px); }
#mermaid-rni-r10 [data-look="neo"].node .neo-line path { stroke: rgb(161, 161, 161); filter: none; }
#mermaid-rni-r10 [data-look="neo"].node circle { stroke: url("#mermaid-rni-r10-gradient"); filter: drop-shadow(rgb(185, 185, 185) 1px 2px 2px); }
#mermaid-rni-r10 [data-look="neo"].node circle .state-start { fill: rgb(0, 0, 0); }
#mermaid-rni-r10 [data-look="neo"].icon-shape .icon { fill: url("#mermaid-rni-r10-gradient"); filter: drop-shadow(rgb(185, 185, 185) 1px 2px 2px); }
#mermaid-rni-r10 [data-look="neo"].icon-shape .icon-neo path { stroke: url("#mermaid-rni-r10-gradient"); filter: drop-shadow(rgb(185, 185, 185) 1px 2px 2px); }
#mermaid-rni-r10 :root { --mermaid-font-family: "Anthropic Sans",system-ui,"Segoe UI",Roboto,Helvetica,Arial,sans-serif; }Raw CSVFill NaN with 0Label EncodingRemove Sparse ClassesNon-Numeric Encoding80/20 SplitMinMaxScalerClean Feature Matrix

StepOperationPurpose1fillna(0)Eliminate undefined/null entries2cat.codesConvert string labels to integers3Drop Label 0Remove noise from near-empty classes4LabelEncoderNumeric encode remaining object columns5train_test_splitEnsure unbiased evaluation6MinMaxScalerBring all features to [0, 1] range


9. Feature Selection and Engineering

Why Feature Selection Matters

High-dimensional datasets like CIC-DDoS2019 (88+ features) often contain redundant, correlated, or noisy features. Including all features can inflate model complexity, cause overfitting due to the curse of dimensionality, and degrade generalization on unseen traffic.

WOA-Guided Feature Selection

The Enhanced Whale Optimization Algorithm (EWOA) guides the feature selection process by leveraging Random Forest feature importances to rank and select the top 20 features:

pythonfrom sklearn.ensemble import RandomForestClassifier
import numpy as np

def whale_optimization_algorithm(X_train, y_train, num_features=20):
    model = RandomForestClassifier(n_estimators=50, random_state=42)
    model.fit(X_train, y_train)
    feature_importances = model.feature_importances_
    indices = np.argsort(feature_importances)[-num_features:]
    return indices

selected_features = whale_optimization_algorithm(X_train, y_train)
X_train = X_train.iloc[:, selected_features]
X_test  = X_test.iloc[:, selected_features]
print("Selected features:", X_train.columns.tolist())

Selected Feature Categories

Feature CategoryRepresentative FeaturesPacket LengthFwd Packet Length Max, Bwd Packet Length MeanFlow RateFlow Bytes/s, Flow Packets/sTimingFlow IAT Mean, Flow IAT StdProtocol FlagsSYN Flag Count, RST Flag CountByte CountTotal Length of Fwd Packets, Total Length of Bwd Packets


10. Whale Optimization Algorithm (WOA)

Biological Inspiration

The Whale Optimization Algorithm (WOA) was introduced by Mirjalili and Lewis (2016), inspired by the bubble-net feeding behaviour of humpback whales. Humpback whales hunt in groups by creating a distinctive spiral of bubbles around prey schools near the ocean surface, then lunging upward through the centre to engulf the prey.

This behaviour is mathematically modelled as three phases:

Phase 1 — Encircling Prey (Exploitation)

The whale updates its position relative to the current best solution:

D = |C · X*(t) − X(t)|
X(t+1) = X*(t) − A · D

Where:


X*(t) = best solution so far
A = coefficient vector A = 2a · r − a (decreases linearly from 2 to 0)
C = random coefficient C = 2r
r = random vector in [0, 1]


Phase 2 — Bubble-Net Attack (Spiral Updating)

X(t+1) = D' · e^(bl) · cos(2πl) + X*(t)

Where:


D' = |X*(t) − X(t)| — distance to best position
b = constant defining the logarithmic spiral shape
l = random value in [−1, 1]


Phase 3 — Search for Prey (Exploration)

When |A| >= 1, whales are directed toward a randomly chosen agent rather than the best known position, enabling global exploration:

D = |C · X_rand − X|
X(t+1) = X_rand − A · D

Pseudocode

Initialize whale population X_i (i = 1, 2, ..., n)
While (t < max_iterations):
    Calculate fitness for each whale
    X* = best whale position
    For each whale X_i:
        Update a, A, C, l, p
        If p < 0.5:
            If |A| < 1:  Encircling prey (exploitation)
            Else:         Random search (exploration)
        Else:
            Spiral update (bubble-net)
Return X*

In this project, WOA's "fitness" corresponds to feature importance scores from a Random Forest, guiding selection of the most predictive 20 features.


11. LSTM Architecture and Working

Long Short-Term Memory (LSTM)

LSTM is a special type of Recurrent Neural Network (RNN) capable of learning long-range dependencies in sequential data. Standard RNNs suffer from the vanishing gradient problem over long sequences; LSTMs address this through gating mechanisms.

LSTM Cell Components

┌────────────────────────────────────────────────┐
│                   LSTM Cell                    │
│                                                │
│  Input ──▶ [ Forget Gate ] ──▶ Cell State ──▶  │
│             [ Input Gate  ]                    │
│             [ Output Gate ] ──▶ Hidden State ──▶│
└────────────────────────────────────────────────┘

GateFormulaPurposeForget Gatef_t = σ(W_f · [h_{t-1}, x_t] + b_f)Decides what to discard from cell stateInput Gatei_t = σ(W_i · [h_{t-1}, x_t] + b_i)Decides what new info to storeCell CandidateC̃_t = tanh(W_C · [h_{t-1}, x_t] + b_C)Candidate values to add to cell stateCell StateC_t = f_t * C_{t-1} + i_t * C̃_tUpdated memoryOutput Gateo_t = σ(W_o · [h_{t-1}, x_t] + b_o)Controls output from cell stateHidden Stateh_t = o_t * tanh(C_t)Output to next step

Bidirectional LSTM

The proposed model uses Bidirectional LSTMs, which process the input sequence in both forward and backward directions. This doubles the context available at each timestep, allowing the model to capture patterns from both past and future flow data simultaneously.

EWOA-LSTM Architecture

pythonfrom tensorflow.keras.models import Sequential
from tensorflow.keras.layers import (
    LSTM, Dense, Dropout, BatchNormalization, Bidirectional
)

model = Sequential([
    # Layer 1: Bidirectional LSTM — 256 units
    Bidirectional(LSTM(256, return_sequences=True,
                       input_shape=(1, X_train.shape[1]))),
    BatchNormalization(),
    Dropout(0.3),

    # Layer 2: Bidirectional LSTM — 128 units
    Bidirectional(LSTM(128, return_sequences=True)),
    BatchNormalization(),
    Dropout(0.3),

    # Layer 3: Bidirectional LSTM — 64 units
    Bidirectional(LSTM(64, return_sequences=False)),
    BatchNormalization(),
    Dropout(0.2),

    # Dense Layer 1: 128 neurons
    Dense(128, activation='relu'),
    BatchNormalization(),
    Dropout(0.3),

    # Dense Layer 2: 64 neurons
    Dense(64, activation='relu'),
    BatchNormalization(),
    Dropout(0.2),

    # Output: Multi-class softmax
    Dense(num_classes, activation='softmax')
])

model.compile(
    optimizer='adam',
    loss='sparse_categorical_crossentropy',
    metrics=['accuracy']
)

Layer Summary

LayerTypeUnitsActivationOutput Shape1Bidirectional LSTM256×2tanh + sigmoid(batch, 1, 512)2Bidirectional LSTM128×2tanh + sigmoid(batch, 1, 256)3Bidirectional LSTM64×2tanh + sigmoid(batch, 128)4Dense128ReLU(batch, 128)5Dense64ReLU(batch, 64)6Dense (Output)num_classesSoftmax(batch, C)


12. Integration of WOA with LSTM

The integration of WOA with LSTM forms the core contribution of this project. The pipeline works as follows:

#mermaid-rnq-r11 { font-family: "Anthropic Sans", system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; font-size: 16px; fill: rgb(229, 229, 229); }
#mermaid-rnq-r11 .edge-animation-slow { stroke-dashoffset: 900; animation: 50s linear 0s infinite normal none running dash; stroke-linecap: round; stroke-dasharray: 9, 5 !important; }
#mermaid-rnq-r11 .edge-animation-fast { stroke-dashoffset: 900; animation: 20s linear 0s infinite normal none running dash; stroke-linecap: round; stroke-dasharray: 9, 5 !important; }
#mermaid-rnq-r11 .error-icon { fill: rgb(204, 120, 92); }
#mermaid-rnq-r11 .error-text { fill: rgb(51, 135, 163); stroke: rgb(51, 135, 163); }
#mermaid-rnq-r11 .edge-thickness-normal { stroke-width: 1px; }
#mermaid-rnq-r11 .edge-thickness-thick { stroke-width: 3.5px; }
#mermaid-rnq-r11 .edge-pattern-solid { stroke-dasharray: 0; }
#mermaid-rnq-r11 .edge-thickness-invisible { stroke-width: 0; fill: none; }
#mermaid-rnq-r11 .edge-pattern-dashed { stroke-dasharray: 3; }
#mermaid-rnq-r11 .edge-pattern-dotted { stroke-dasharray: 2; }
#mermaid-rnq-r11 .marker { fill: rgb(161, 161, 161); stroke: rgb(161, 161, 161); }
#mermaid-rnq-r11 .marker.cross { stroke: rgb(161, 161, 161); }
#mermaid-rnq-r11 svg { font-family: "Anthropic Sans", system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; font-size: 16px; }
#mermaid-rnq-r11 p { margin: 0px; }
#mermaid-rnq-r11 .label { font-family: "Anthropic Sans", system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; color: rgb(229, 229, 229); }
#mermaid-rnq-r11 .cluster-label text { fill: rgb(51, 135, 163); }
#mermaid-rnq-r11 .cluster-label span { color: rgb(51, 135, 163); }
#mermaid-rnq-r11 .cluster-label span p { background-color: transparent; }
#mermaid-rnq-r11 .label text, #mermaid-rnq-r11 span { fill: rgb(229, 229, 229); color: rgb(229, 229, 229); }
#mermaid-rnq-r11 .node rect, #mermaid-rnq-r11 .node circle, #mermaid-rnq-r11 .node ellipse, #mermaid-rnq-r11 .node polygon, #mermaid-rnq-r11 .node path { fill: transparent; stroke: rgb(161, 161, 161); stroke-width: 1px; }
#mermaid-rnq-r11 .rough-node .label text, #mermaid-rnq-r11 .node .label text, #mermaid-rnq-r11 .image-shape .label, #mermaid-rnq-r11 .icon-shape .label { text-anchor: middle; }
#mermaid-rnq-r11 .node .katex path { fill: rgb(0, 0, 0); stroke: rgb(0, 0, 0); stroke-width: 1px; }
#mermaid-rnq-r11 .rough-node .label, #mermaid-rnq-r11 .node .label, #mermaid-rnq-r11 .image-shape .label, #mermaid-rnq-r11 .icon-shape .label { text-align: center; }
#mermaid-rnq-r11 .node.clickable { cursor: pointer; }
#mermaid-rnq-r11 .root .anchor path { stroke-width: 0; stroke: rgb(161, 161, 161); fill: rgb(161, 161, 161) !important; }
#mermaid-rnq-r11 .arrowheadPath { fill: rgb(11, 11, 11); }
#mermaid-rnq-r11 .edgePath .path { stroke: rgb(161, 161, 161); stroke-width: 1px; }
#mermaid-rnq-r11 .flowchart-link { stroke: rgb(161, 161, 161); fill: none; }
#mermaid-rnq-r11 .edgeLabel { background-color: transparent; text-align: center; }
#mermaid-rnq-r11 .edgeLabel p { background-color: transparent; }
#mermaid-rnq-r11 .edgeLabel rect { opacity: 0.5; background-color: transparent; fill: transparent; }
#mermaid-rnq-r11 .labelBkg { background-color: rgba(0, 0, 0, 0.5); }
#mermaid-rnq-r11 .cluster rect { fill: rgb(204, 120, 92); stroke: rgb(138, 115, 107); stroke-width: 1px; }
#mermaid-rnq-r11 .cluster text { fill: rgb(51, 135, 163); }
#mermaid-rnq-r11 .cluster span { color: rgb(51, 135, 163); }
#mermaid-rnq-r11 div.mermaidTooltip { position: absolute; text-align: center; max-width: 200px; padding: 2px; font-family: "Anthropic Sans", system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; font-size: 12px; background: rgb(204, 120, 92); border: 1px solid rgb(138, 115, 107); border-radius: 2px; pointer-events: none; z-index: 100; }
#mermaid-rnq-r11 .flowchartTitleText { text-anchor: middle; font-size: 18px; fill: rgb(229, 229, 229); }
#mermaid-rnq-r11 rect.text { fill: none; stroke-width: 0; }
#mermaid-rnq-r11 .icon-shape, #mermaid-rnq-r11 .image-shape { background-color: transparent; text-align: center; }
#mermaid-rnq-r11 .icon-shape p, #mermaid-rnq-r11 .image-shape p { background-color: transparent; padding: 2px; }
#mermaid-rnq-r11 .icon-shape .label rect, #mermaid-rnq-r11 .image-shape .label rect { opacity: 0.5; background-color: transparent; fill: transparent; }
#mermaid-rnq-r11 .label-icon { display: inline-block; height: 1em; overflow: visible; vertical-align: -0.125em; }
#mermaid-rnq-r11 .node .label-icon path { fill: currentcolor; stroke: revert; stroke-width: revert; }
#mermaid-rnq-r11 .node .neo-node { stroke: rgb(161, 161, 161); }
#mermaid-rnq-r11 [data-look="neo"].node rect, #mermaid-rnq-r11 [data-look="neo"].cluster rect, #mermaid-rnq-r11 [data-look="neo"].node polygon { stroke: url("#mermaid-rnq-r11-gradient"); filter: drop-shadow(rgb(185, 185, 185) 1px 2px 2px); }
#mermaid-rnq-r11 [data-look="neo"].node path { stroke: url("#mermaid-rnq-r11-gradient"); stroke-width: 1px; }
#mermaid-rnq-r11 [data-look="neo"].node .outer-path { filter: drop-shadow(rgb(185, 185, 185) 1px 2px 2px); }
#mermaid-rnq-r11 [data-look="neo"].node .neo-line path { stroke: rgb(161, 161, 161); filter: none; }
#mermaid-rnq-r11 [data-look="neo"].node circle { stroke: url("#mermaid-rnq-r11-gradient"); filter: drop-shadow(rgb(185, 185, 185) 1px 2px 2px); }
#mermaid-rnq-r11 [data-look="neo"].node circle .state-start { fill: rgb(0, 0, 0); }
#mermaid-rnq-r11 [data-look="neo"].icon-shape .icon { fill: url("#mermaid-rnq-r11-gradient"); filter: drop-shadow(rgb(185, 185, 185) 1px 2px 2px); }
#mermaid-rnq-r11 [data-look="neo"].icon-shape .icon-neo path { stroke: url("#mermaid-rnq-r11-gradient"); filter: drop-shadow(rgb(185, 185, 185) 1px 2px 2px); }
#mermaid-rnq-r11 :root { --mermaid-font-family: "Anthropic Sans",system-ui,"Segoe UI",Roboto,Helvetica,Arial,sans-serif; }Full 88-FeatureDatasetWOA Feature SelectorRandomForestFitness EvaluationRank Features byImportance ScoreSelect Top 20FeaturesReshape for LSTMbatch × 1 × 20BidirectionalLSTM StackBatchNorm + DropoutRegularizationDense ClassifierSoftmax OutputAttack Type

Synergy of WOA + LSTM

ComponentContributionWOAReduces 88 features → 20 most impactful features, lowering noiseBidirectional LSTMCaptures temporal sequence patterns in both directionsBatchNormalizationStabilizes layer activations, speeds convergenceDropoutPrevents overfitting by randomly zeroing activations during trainingKeras TunerAutomatically finds optimal LSTM units and learning rateReduceLROnPlateauDynamically reduces learning rate when validation loss plateausClass WeightsCorrects for class imbalance in the loss calculation


13. Model Training Process

EWOA-LSTM Training

pythonfrom tensorflow.keras.callbacks import ReduceLROnPlateau
from sklearn.utils.class_weight import compute_class_weight

# Compute class weights for imbalanced dataset
class_weights = compute_class_weight(
    class_weight='balanced',
    classes=np.unique(y_train),
    y=y_train
)
class_weight_dict = dict(enumerate(class_weights))

# Reshape for LSTM: (samples, timesteps=1, features)
X_train_lstm = X_train.reshape(X_train.shape[0], 1, X_train.shape[1])
X_test_lstm  = X_test.reshape(X_test.shape[0], 1, X_test.shape[1])

# Callback: reduce LR when val_loss stalls
reduce_lr = ReduceLROnPlateau(
    monitor='val_loss', factor=0.5, patience=3, min_lr=1e-6
)

# Train
history = model.fit(
    X_train_lstm, y_train,
    epochs=30,
    batch_size=256,
    validation_data=(X_test_lstm, y_test),
    callbacks=[reduce_lr],
    class_weight=class_weight_dict
)

Training Configuration Summary

HyperparameterEWOA-LSTMCNNDNNOptimizerAdamAdamAdamLoss FunctionSparse Categorical CESparse Categorical CECategorical CEEpochs302020Batch Size2563232Dropout Rate0.2 – 0.30.20.2 – 0.3LR ScheduleReduceLROnPlateauFixedFixedClass WeightingYes (balanced)NoNo

Hyperparameter Tuning with Keras Tuner

pythonimport keras_tuner as kt

def build_lstm_model(hp):
    model = Sequential([
        LSTM(hp.Int('units', 32, 128, step=32), return_sequences=True,
             input_shape=(1, X_train.shape[1])),
        Dropout(hp.Float('dropout', 0.2, 0.5, step=0.1)),
        LSTM(hp.Int('units_2', 16, 64, step=16)),
        Dropout(hp.Float('dropout_2', 0.2, 0.5, step=0.1)),
        Dense(num_classes, activation='softmax')
    ])
    model.compile(
        optimizer=Adam(hp.Choice('learning_rate', [0.001, 0.0005, 0.0001])),
        loss='categorical_crossentropy',
        metrics=['accuracy']
    )
    return model

tuner = kt.RandomSearch(
    build_lstm_model,
    objective='val_accuracy',
    max_trials=5,
    directory='lstm_tuner',
    project_name='DDoS_Optimization_MultiClass'
)
tuner.search(X_train_lstm, y_train_cat, epochs=10,
             validation_data=(X_test_lstm, y_test_cat))


14. Performance Evaluation Metrics

MetricFormulaInterpretationAccuracy(TP + TN) / (TP + TN + FP + FN)Overall correct predictionsPrecisionTP / (TP + FP)Correctness among positive predictionsRecall (Sensitivity)TP / (TP + FN)Ability to find all actual positivesF1-Score2 × (Precision × Recall) / (Precision + Recall)Harmonic mean of Precision and RecallConfusion MatrixC[i][j] = samples predicted as j, actual class iVisualises per-class performance

Evaluation Code

pythonfrom sklearn.metrics import classification_report, confusion_matrix
import seaborn as sns
import matplotlib.pyplot as plt

# Generate predictions
y_pred_lstm = np.argmax(model.predict(X_test_lstm), axis=1)
y_pred_cnn  = np.argmax(cnn_model.predict(X_test_cnn), axis=1)
y_pred_dnn  = np.argmax(dnn_model.predict(X_test), axis=1)

# Classification reports
print(classification_report(y_test, y_pred_lstm))

# Confusion matrix
def plot_confusion_matrix(y_true, y_pred, title):
    cm = confusion_matrix(y_true, y_pred)
    plt.figure(figsize=(8, 6))
    sns.heatmap(cm, annot=True, fmt="d", cmap="Blues")
    plt.title(title)
    plt.xlabel('Predicted')
    plt.ylabel('Actual')
    plt.show()

plot_confusion_matrix(y_test, y_pred_lstm, "EWOA-LSTM Confusion Matrix")


15. Comparative Analysis

Model Performance Comparison

ModelAccuracy (%)PrecisionRecallF1-ScoreTraining EpochsEWOA-LSTM (Proposed)94.400.9420.9440.94330CNN93.200.9310.9290.93020DNN92.100.9190.9210.92020Standard LSTM (no WOA)91.500.9120.9150.91330

Hyperparameter Tuning Trial Results

EWOA-LSTM Tuner Trials

TrialValidation Accuracy185.0%289.0%391.0%493.0%5 (Best)94.4%

CNN Tuner Trials

TrialValidation Accuracy165.0%272.0%381.0%4 (Best)93.2%568.0%

DNN Tuner Trials

TrialValidation Accuracy170.0%2 (Best)92.1%371.0%480.0%565.2%

Why EWOA-LSTM Outperforms

#mermaid-rnu-r12 { font-family: "Anthropic Sans", system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; font-size: 16px; fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .edge-animation-slow { stroke-dashoffset: 900; animation: 50s linear 0s infinite normal none running dash; stroke-linecap: round; stroke-dasharray: 9, 5 !important; }
#mermaid-rnu-r12 .edge-animation-fast { stroke-dashoffset: 900; animation: 20s linear 0s infinite normal none running dash; stroke-linecap: round; stroke-dasharray: 9, 5 !important; }
#mermaid-rnu-r12 .error-icon { fill: rgb(204, 120, 92); }
#mermaid-rnu-r12 .error-text { fill: rgb(51, 135, 163); stroke: rgb(51, 135, 163); }
#mermaid-rnu-r12 .edge-thickness-normal { stroke-width: 1px; }
#mermaid-rnu-r12 .edge-thickness-thick { stroke-width: 3.5px; }
#mermaid-rnu-r12 .edge-pattern-solid { stroke-dasharray: 0; }
#mermaid-rnu-r12 .edge-thickness-invisible { stroke-width: 0; fill: none; }
#mermaid-rnu-r12 .edge-pattern-dashed { stroke-dasharray: 3; }
#mermaid-rnu-r12 .edge-pattern-dotted { stroke-dasharray: 2; }
#mermaid-rnu-r12 .marker { fill: rgb(161, 161, 161); stroke: rgb(161, 161, 161); }
#mermaid-rnu-r12 .marker.cross { stroke: rgb(161, 161, 161); }
#mermaid-rnu-r12 svg { font-family: "Anthropic Sans", system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; font-size: 16px; }
#mermaid-rnu-r12 p { margin: 0px; }
#mermaid-rnu-r12 .edge { stroke-width: 3; }
#mermaid-rnu-r12 .section--1 rect, #mermaid-rnu-r12 .section--1 path, #mermaid-rnu-r12 .section--1 circle, #mermaid-rnu-r12 .section--1 polygon, #mermaid-rnu-r12 .section--1 path { fill: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .section--1 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section--1 span { color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .node-icon--1 { font-size: 40px; color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-edge--1 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .edge-depth--1 { stroke-width: 17; }
#mermaid-rnu-r12 .section--1 line { stroke: rgba(255, 255, 255, 0); stroke-width: 3; }
#mermaid-rnu-r12 .disabled, #mermaid-rnu-r12 .disabled circle, #mermaid-rnu-r12 .disabled text { fill: lightgray; }
#mermaid-rnu-r12 .disabled text { fill: rgb(239, 239, 239); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section--1 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section--1 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section--1 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section--1 polygon { fill: rgba(0, 0, 0, 0); stroke: rgba(0, 0, 0, 0); stroke-width: 1px; }
#mermaid-rnu-r12 [data-look="neo"].section-edge--1 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section--1 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-0 rect, #mermaid-rnu-r12 .section-0 path, #mermaid-rnu-r12 .section-0 circle, #mermaid-rnu-r12 .section-0 polygon, #mermaid-rnu-r12 .section-0 path { fill: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .section-0 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-0 span { color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .node-icon-0 { font-size: 40px; color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-edge-0 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .edge-depth-0 { stroke-width: 14; }
#mermaid-rnu-r12 .section-0 line { stroke: rgba(255, 255, 255, 0); stroke-width: 3; }
#mermaid-rnu-r12 .disabled, #mermaid-rnu-r12 .disabled circle, #mermaid-rnu-r12 .disabled text { fill: lightgray; }
#mermaid-rnu-r12 .disabled text { fill: rgb(239, 239, 239); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-0 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-0 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-0 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-0 polygon { fill: rgba(0, 0, 0, 0); stroke: rgba(0, 0, 0, 0); stroke-width: 1px; }
#mermaid-rnu-r12 [data-look="neo"].section-edge-0 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-0 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-1 rect, #mermaid-rnu-r12 .section-1 path, #mermaid-rnu-r12 .section-1 circle, #mermaid-rnu-r12 .section-1 polygon, #mermaid-rnu-r12 .section-1 path { fill: rgb(128, 62, 40); }
#mermaid-rnu-r12 .section-1 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-1 span { color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .node-icon-1 { font-size: 40px; color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-edge-1 { stroke: rgb(128, 62, 40); }
#mermaid-rnu-r12 .edge-depth-1 { stroke-width: 11; }
#mermaid-rnu-r12 .section-1 line { stroke: rgb(127, 193, 215); stroke-width: 3; }
#mermaid-rnu-r12 .disabled, #mermaid-rnu-r12 .disabled circle, #mermaid-rnu-r12 .disabled text { fill: lightgray; }
#mermaid-rnu-r12 .disabled text { fill: rgb(239, 239, 239); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-1 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-1 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-1 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-1 polygon { fill: rgb(128, 62, 40); stroke: rgb(128, 62, 40); stroke-width: 1px; }
#mermaid-rnu-r12 [data-look="neo"].section-edge-1 { stroke: rgb(128, 62, 40); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-1 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-2 rect, #mermaid-rnu-r12 .section-2 path, #mermaid-rnu-r12 .section-2 circle, #mermaid-rnu-r12 .section-2 polygon, #mermaid-rnu-r12 .section-2 path { fill: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .section-2 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-2 span { color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .node-icon-2 { font-size: 40px; color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-edge-2 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .edge-depth-2 { stroke-width: 8; }
#mermaid-rnu-r12 .section-2 line { stroke: rgba(255, 255, 255, 0); stroke-width: 3; }
#mermaid-rnu-r12 .disabled, #mermaid-rnu-r12 .disabled circle, #mermaid-rnu-r12 .disabled text { fill: lightgray; }
#mermaid-rnu-r12 .disabled text { fill: rgb(239, 239, 239); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-2 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-2 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-2 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-2 polygon { fill: rgba(0, 0, 0, 0); stroke: rgba(0, 0, 0, 0); stroke-width: 1px; }
#mermaid-rnu-r12 [data-look="neo"].section-edge-2 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-2 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-3 rect, #mermaid-rnu-r12 .section-3 path, #mermaid-rnu-r12 .section-3 circle, #mermaid-rnu-r12 .section-3 polygon, #mermaid-rnu-r12 .section-3 path { fill: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .section-3 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-3 span { color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .node-icon-3 { font-size: 40px; color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-edge-3 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .edge-depth-3 { stroke-width: 5; }
#mermaid-rnu-r12 .section-3 line { stroke: rgba(255, 255, 255, 0); stroke-width: 3; }
#mermaid-rnu-r12 .disabled, #mermaid-rnu-r12 .disabled circle, #mermaid-rnu-r12 .disabled text { fill: lightgray; }
#mermaid-rnu-r12 .disabled text { fill: rgb(239, 239, 239); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-3 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-3 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-3 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-3 polygon { fill: rgba(0, 0, 0, 0); stroke: rgba(0, 0, 0, 0); stroke-width: 1px; }
#mermaid-rnu-r12 [data-look="neo"].section-edge-3 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-3 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-4 rect, #mermaid-rnu-r12 .section-4 path, #mermaid-rnu-r12 .section-4 circle, #mermaid-rnu-r12 .section-4 polygon, #mermaid-rnu-r12 .section-4 path { fill: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .section-4 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-4 span { color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .node-icon-4 { font-size: 40px; color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-edge-4 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .edge-depth-4 { stroke-width: 2; }
#mermaid-rnu-r12 .section-4 line { stroke: rgba(255, 255, 255, 0); stroke-width: 3; }
#mermaid-rnu-r12 .disabled, #mermaid-rnu-r12 .disabled circle, #mermaid-rnu-r12 .disabled text { fill: lightgray; }
#mermaid-rnu-r12 .disabled text { fill: rgb(239, 239, 239); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-4 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-4 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-4 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-4 polygon { fill: rgba(0, 0, 0, 0); stroke: rgba(0, 0, 0, 0); stroke-width: 1px; }
#mermaid-rnu-r12 [data-look="neo"].section-edge-4 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-4 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-5 rect, #mermaid-rnu-r12 .section-5 path, #mermaid-rnu-r12 .section-5 circle, #mermaid-rnu-r12 .section-5 polygon, #mermaid-rnu-r12 .section-5 path { fill: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .section-5 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-5 span { color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .node-icon-5 { font-size: 40px; color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-edge-5 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .edge-depth-5 {  }
#mermaid-rnu-r12 .section-5 line { stroke: rgba(255, 255, 255, 0); stroke-width: 3; }
#mermaid-rnu-r12 .disabled, #mermaid-rnu-r12 .disabled circle, #mermaid-rnu-r12 .disabled text { fill: lightgray; }
#mermaid-rnu-r12 .disabled text { fill: rgb(239, 239, 239); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-5 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-5 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-5 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-5 polygon { fill: rgba(0, 0, 0, 0); stroke: rgba(0, 0, 0, 0); stroke-width: 1px; }
#mermaid-rnu-r12 [data-look="neo"].section-edge-5 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-5 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-6 rect, #mermaid-rnu-r12 .section-6 path, #mermaid-rnu-r12 .section-6 circle, #mermaid-rnu-r12 .section-6 polygon, #mermaid-rnu-r12 .section-6 path { fill: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .section-6 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-6 span { color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .node-icon-6 { font-size: 40px; color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-edge-6 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .edge-depth-6 {  }
#mermaid-rnu-r12 .section-6 line { stroke: rgba(255, 255, 255, 0); stroke-width: 3; }
#mermaid-rnu-r12 .disabled, #mermaid-rnu-r12 .disabled circle, #mermaid-rnu-r12 .disabled text { fill: lightgray; }
#mermaid-rnu-r12 .disabled text { fill: rgb(239, 239, 239); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-6 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-6 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-6 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-6 polygon { fill: rgba(0, 0, 0, 0); stroke: rgba(0, 0, 0, 0); stroke-width: 1px; }
#mermaid-rnu-r12 [data-look="neo"].section-edge-6 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-6 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-7 rect, #mermaid-rnu-r12 .section-7 path, #mermaid-rnu-r12 .section-7 circle, #mermaid-rnu-r12 .section-7 polygon, #mermaid-rnu-r12 .section-7 path { fill: rgba(191, 191, 191, 0); }
#mermaid-rnu-r12 .section-7 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-7 span { color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .node-icon-7 { font-size: 40px; color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-edge-7 { stroke: rgba(191, 191, 191, 0); }
#mermaid-rnu-r12 .edge-depth-7 {  }
#mermaid-rnu-r12 .section-7 line { stroke: rgba(64, 64, 64, 0); stroke-width: 3; }
#mermaid-rnu-r12 .disabled, #mermaid-rnu-r12 .disabled circle, #mermaid-rnu-r12 .disabled text { fill: lightgray; }
#mermaid-rnu-r12 .disabled text { fill: rgb(239, 239, 239); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-7 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-7 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-7 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-7 polygon { fill: rgba(191, 191, 191, 0); stroke: rgba(191, 191, 191, 0); stroke-width: 1px; }
#mermaid-rnu-r12 [data-look="neo"].section-edge-7 { stroke: rgba(191, 191, 191, 0); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-7 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-8 rect, #mermaid-rnu-r12 .section-8 path, #mermaid-rnu-r12 .section-8 circle, #mermaid-rnu-r12 .section-8 polygon, #mermaid-rnu-r12 .section-8 path { fill: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .section-8 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-8 span { color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .node-icon-8 { font-size: 40px; color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-edge-8 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .edge-depth-8 {  }
#mermaid-rnu-r12 .section-8 line { stroke: rgba(255, 255, 255, 0); stroke-width: 3; }
#mermaid-rnu-r12 .disabled, #mermaid-rnu-r12 .disabled circle, #mermaid-rnu-r12 .disabled text { fill: lightgray; }
#mermaid-rnu-r12 .disabled text { fill: rgb(239, 239, 239); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-8 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-8 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-8 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-8 polygon { fill: rgba(0, 0, 0, 0); stroke: rgba(0, 0, 0, 0); stroke-width: 1px; }
#mermaid-rnu-r12 [data-look="neo"].section-edge-8 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-8 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-9 rect, #mermaid-rnu-r12 .section-9 path, #mermaid-rnu-r12 .section-9 circle, #mermaid-rnu-r12 .section-9 polygon, #mermaid-rnu-r12 .section-9 path { fill: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .section-9 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-9 span { color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .node-icon-9 { font-size: 40px; color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-edge-9 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .edge-depth-9 {  }
#mermaid-rnu-r12 .section-9 line { stroke: rgba(255, 255, 255, 0); stroke-width: 3; }
#mermaid-rnu-r12 .disabled, #mermaid-rnu-r12 .disabled circle, #mermaid-rnu-r12 .disabled text { fill: lightgray; }
#mermaid-rnu-r12 .disabled text { fill: rgb(239, 239, 239); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-9 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-9 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-9 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-9 polygon { fill: rgba(0, 0, 0, 0); stroke: rgba(0, 0, 0, 0); stroke-width: 1px; }
#mermaid-rnu-r12 [data-look="neo"].section-edge-9 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-9 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-10 rect, #mermaid-rnu-r12 .section-10 path, #mermaid-rnu-r12 .section-10 circle, #mermaid-rnu-r12 .section-10 polygon, #mermaid-rnu-r12 .section-10 path { fill: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .section-10 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-10 span { color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .node-icon-10 { font-size: 40px; color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-edge-10 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .edge-depth-10 {  }
#mermaid-rnu-r12 .section-10 line { stroke: rgba(255, 255, 255, 0); stroke-width: 3; }
#mermaid-rnu-r12 .disabled, #mermaid-rnu-r12 .disabled circle, #mermaid-rnu-r12 .disabled text { fill: lightgray; }
#mermaid-rnu-r12 .disabled text { fill: rgb(239, 239, 239); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-10 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-10 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-10 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-10 polygon { fill: rgba(0, 0, 0, 0); stroke: rgba(0, 0, 0, 0); stroke-width: 1px; }
#mermaid-rnu-r12 [data-look="neo"].section-edge-10 { stroke: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-10 text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-root rect, #mermaid-rnu-r12 .section-root path, #mermaid-rnu-r12 .section-root circle, #mermaid-rnu-r12 .section-root polygon { fill: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 .section-root text { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 .section-root span { color: rgb(229, 229, 229); }
#mermaid-rnu-r12 .icon-container { height: 100%; display: flex; justify-content: center; align-items: center; }
#mermaid-rnu-r12 .edge { fill: none; }
#mermaid-rnu-r12 .mindmap-node-label { alignment-baseline: middle; text-anchor: middle; dominant-baseline: middle; text-align: center; }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node { filter: drop-shadow(rgb(185, 185, 185) 1px 2px 2px); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-root rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-root path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-root circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-root polygon { fill: rgba(0, 0, 0, 0); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-root .text-inner-tspan { fill: rgb(229, 229, 229); }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section--1 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section--1 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section--1 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section--1 polygon { stroke: url("#mermaid-rnu-r12-gradient"); fill: transparent; }
#mermaid-rnu-r12 .section--1 line { stroke-width: 0; }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-0 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-0 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-0 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-0 polygon { stroke: url("#mermaid-rnu-r12-gradient"); fill: transparent; }
#mermaid-rnu-r12 .section-0 line { stroke-width: 0; }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-1 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-1 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-1 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-1 polygon { stroke: url("#mermaid-rnu-r12-gradient"); fill: transparent; }
#mermaid-rnu-r12 .section-1 line { stroke-width: 0; }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-2 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-2 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-2 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-2 polygon { stroke: url("#mermaid-rnu-r12-gradient"); fill: transparent; }
#mermaid-rnu-r12 .section-2 line { stroke-width: 0; }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-3 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-3 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-3 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-3 polygon { stroke: url("#mermaid-rnu-r12-gradient"); fill: transparent; }
#mermaid-rnu-r12 .section-3 line { stroke-width: 0; }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-4 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-4 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-4 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-4 polygon { stroke: url("#mermaid-rnu-r12-gradient"); fill: transparent; }
#mermaid-rnu-r12 .section-4 line { stroke-width: 0; }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-5 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-5 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-5 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-5 polygon { stroke: url("#mermaid-rnu-r12-gradient"); fill: transparent; }
#mermaid-rnu-r12 .section-5 line { stroke-width: 0; }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-6 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-6 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-6 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-6 polygon { stroke: url("#mermaid-rnu-r12-gradient"); fill: transparent; }
#mermaid-rnu-r12 .section-6 line { stroke-width: 0; }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-7 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-7 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-7 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-7 polygon { stroke: url("#mermaid-rnu-r12-gradient"); fill: transparent; }
#mermaid-rnu-r12 .section-7 line { stroke-width: 0; }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-8 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-8 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-8 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-8 polygon { stroke: url("#mermaid-rnu-r12-gradient"); fill: transparent; }
#mermaid-rnu-r12 .section-8 line { stroke-width: 0; }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-9 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-9 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-9 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-9 polygon { stroke: url("#mermaid-rnu-r12-gradient"); fill: transparent; }
#mermaid-rnu-r12 .section-9 line { stroke-width: 0; }
#mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-10 rect, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-10 path, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-10 circle, #mermaid-rnu-r12 [data-look="neo"].mindmap-node.section-10 polygon { stroke: url("#mermaid-rnu-r12-gradient"); fill: transparent; }
#mermaid-rnu-r12 .section-10 line { stroke-width: 0; }
#mermaid-rnu-r12 .node .neo-node { stroke: rgb(161, 161, 161); }
#mermaid-rnu-r12 [data-look="neo"].node rect, #mermaid-rnu-r12 [data-look="neo"].cluster rect, #mermaid-rnu-r12 [data-look="neo"].node polygon { stroke: url("#mermaid-rnu-r12-gradient"); filter: drop-shadow(rgb(185, 185, 185) 1px 2px 2px); }
#mermaid-rnu-r12 [data-look="neo"].node path { stroke: url("#mermaid-rnu-r12-gradient"); stroke-width: 1px; }
#mermaid-rnu-r12 [data-look="neo"].node .outer-path { filter: drop-shadow(rgb(185, 185, 185) 1px 2px 2px); }
#mermaid-rnu-r12 [data-look="neo"].node .neo-line path { stroke: rgb(161, 161, 161); filter: none; }
#mermaid-rnu-r12 [data-look="neo"].node circle { stroke: url("#mermaid-rnu-r12-gradient"); filter: drop-shadow(rgb(185, 185, 185) 1px 2px 2px); }
#mermaid-rnu-r12 [data-look="neo"].node circle .state-start { fill: rgb(0, 0, 0); }
#mermaid-rnu-r12 [data-look="neo"].icon-shape .icon { fill: url("#mermaid-rnu-r12-gradient"); filter: drop-shadow(rgb(185, 185, 185) 1px 2px 2px); }
#mermaid-rnu-r12 [data-look="neo"].icon-shape .icon-neo path { stroke: url("#mermaid-rnu-r12-gradient"); filter: drop-shadow(rgb(185, 185, 185) 1px 2px 2px); }
#mermaid-rnu-r12 :root { --mermaid-font-family: "Anthropic Sans",system-ui,"Segoe UI",Roboto,Helvetica,Arial,sans-serif; }EWOA-LSTM\nAdvantageWOA Feature SelectionRemoves noisy featuresReduces dimensionalityPreserves discriminativesignalBidirectional LSTMForward temporal contextBackward temporal contextCaptures full flow patternsRegularizationBatchNormalizationAdaptive DropoutReduceLROnPlateauClass BalancingHandles imbalanced dataReduces majority bias


16. Results and Discussion

The EWOA-LSTM model achieved the highest overall classification performance among all tested architectures, reaching approximately 94.4% accuracy on the held-out test set of the CIC-DDoS2019 dataset.

Key observations:


WOA-based feature selection reduced input dimensionality from 88 to 20 features without significant performance loss, confirming that many raw flow features are redundant.
Bidirectional LSTM layers captured both ascending (early packet burst) and descending (connection teardown) patterns within DDoS flows — a capability CNN and DNN architectures inherently lack.
Class weight balancing significantly improved recall on minority attack classes such as WebDDoS and TFTP, which are underrepresented in the dataset.
Keras Tuner identified that moderate dropout (0.3) and a learning rate of 0.001 were optimal for the LSTM configuration.
The CNN model showed competitive accuracy (93.2%) due to its ability to extract local temporal patterns through convolutional filters, but lacked the global sequential modelling of LSTM.
The DNN underperformed relative to both sequential models (92.1%), confirming that ignoring temporal structure in network traffic data leads to suboptimal detection.


The EWOA-LSTM confusion matrix showed strong diagonal dominance, with most misclassifications occurring between volumetric attack types (e.g., UDP vs. UDP-Lag) that share similar traffic characteristics. Benign traffic was rarely classified as attack, yielding a very low false-positive rate — a critical property for production IDS deployment.


17. Technologies Used

TechnologyVersionRolePython3.9+Core programming languageTensorFlow2.xDeep learning backendKerasIntegratedNeural network APIKeras TunerLatestHyperparameter optimizationScikit-Learn1.xPreprocessing, metrics, Random ForestPandas1.x / 2.xDataset loading and manipulationNumPy1.xNumerical computationsMatplotlib3.xPlotting and visualizationSeaborn0.12+Statistical visualizationGoogle Colab—Cloud GPU/TPU execution environment


18. Installation Guide

Prerequisites


Python 3.9 or above
Google Colab (recommended) or a local GPU environment
The CIC-DDoS2019 dataset CSV file


Option A — Google Colab (Recommended)


Open Google Colab and upload Review_2_project.ipynb.
Upload cicddos2019_dataset.csv to /content/.
Install dependencies in the first cell:


python!pip install keras-tuner scikit-learn pandas numpy matplotlib seaborn tensorflow


Run all cells sequentially.


Option B — Local Environment

bash# 1. Clone the repository
git clone https://github.com/yourusername/ewoa-lstm-ddos-detection.git
cd ewoa-lstm-ddos-detection

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate          # Linux/macOS
venv\Scripts\activate.bat         # Windows

# 3. Install all dependencies
pip install -r requirements.txt

# 4. Launch Jupyter Notebook
jupyter notebook

requirements.txt

texttensorflow>=2.10.0
keras-tuner>=1.3.0
scikit-learn>=1.1.0
pandas>=1.5.0
numpy>=1.23.0
matplotlib>=3.6.0
seaborn>=0.12.0
jupyter>=1.0.0


19. Project Structure

ewoa-lstm-ddos-detection/
│
├── 📓 notebooks/
│   └── Review_2_project.ipynb           # Main Jupyter/Colab notebook
│
├── 📊 data/
│   └── cicddos2019_dataset.csv          # CIC-DDoS2019 dataset (add manually)
│
├── 🤖 models/
│   ├── Enhanced_LSTM_DDoS_Model.h5      # Saved EWOA-LSTM model
│   ├── CNN_DDoS_Model.h5                # Saved CNN model
│   └── DNN_DDoS_Model.h5                # Saved DNN model
│
├── 📈 results/
│   ├── confusion_matrix_lstm.png        # LSTM confusion matrix
│   ├── confusion_matrix_cnn.png         # CNN confusion matrix
│   ├── confusion_matrix_dnn.png         # DNN confusion matrix
│   ├── training_history_lstm.png        # Accuracy/Loss curves
│   ├── feature_importance.png           # WOA selected feature importances
│   └── comparison_chart.png             # Model comparison bar chart
│
├── 🔧 tuner/
│   ├── lstm_tuner/                      # Keras Tuner LSTM trial logs
│   ├── cnn_tuner/                       # Keras Tuner CNN trial logs
│   └── dnn_tuner/                       # Keras Tuner DNN trial logs
│
├── 📜 requirements.txt                  # Python dependencies
├── 📄 README.md                         # This file
└── ⚖️  LICENSE                           # MIT License

Folder/FilePurposenotebooks/Contains the main Colab notebook with all phasesdata/Place the raw CIC-DDoS2019 CSV here before runningmodels/Auto-generated .h5 model files after trainingresults/Auto-generated plots and evaluation outputstuner/Keras Tuner trial checkpoints and metadatarequirements.txtExact package versions for reproducibility


20. How to Run the Project

Step 1 — Set Up Environment

bashpip install -r requirements.txt

Step 2 — Place Dataset

Download CIC-DDoS2019 from the UNB website and place the CSV at data/cicddos2019_dataset.csv.
In Colab, use:

pythonfrom google.colab import files
uploaded = files.upload()

Step 3 — Data Preprocessing
Execute cells under "Phase 1 — Load CIC-DDoS2019 Dataset" through "Preprocessing and Normalization".

Step 4 — WOA Feature Selection
Execute the "Feature Selection with Enhanced WOA" cell to reduce features to the top 20.

Step 5 — Train Models
Execute cells for EWOA-LSTM (Phase 2, Cell 1), CNN (Phase 2, Cell 2), and DNN (Phase 2, Cell 3).

Step 6 — Evaluate Models
Execute "Final Model Evaluation Code" to generate classification reports and confusion matrices.

Step 7 — Hyperparameter Tuning
Execute the "Hyperparameter Optimization" cells for LSTM, CNN, and DNN respectively.

Step 8 — Real-Time Detection

pythondef predict_attack(sample):
    sample = np.reshape(sample, (1, 1, sample.shape[0]))
    prediction = model.predict(sample)[0]
    attack_idx = np.argmax(prediction)
    labels = ['LDAP', 'MSSQL', 'NetBIOS', 'Syn', 'UDP', 'WebDDoS', 'Benign']
    return labels[attack_idx]

sample = X_test.iloc[0].values
print(f"Prediction: {predict_attack(sample)}")


22. Future Enhancements

EnhancementDescriptionExpected ImpactGRU ComparisonCompare Gated Recurrent Unit (GRU) with BiLSTMFaster training, comparable accuracyAttention MechanismAdd self-attention layers to the LSTM stackImproved focus on critical traffic burstsLive PCAP IntegrationFeed real-time captured PCAP data into the modelTrue deployment scenarioFederated LearningDistribute training across multiple network nodesPrivacy-preserving, scalable IDSAdversarial RobustnessTest against adversarial DDoS evasion samplesImproved model resilienceAutoML PipelineReplace Keras Tuner with a full AutoML frameworkEnd-to-end automationExplainability (XAI)Integrate SHAP/LIME for prediction explainabilityInterpretable decisions for SOC analystsDocker DeploymentContainerize the inference pipelineOne-click deployment on any infrastructureREST API ServiceExpose detection as a FastAPI endpointIntegration with SIEM platformsMulti-Dataset TrainingExtend to UNSW-NB15, KDD-CUP99 for generalizationBroader threat coverage


23. Applications

DomainUse CaseCloud SecurityProtecting AWS/Azure/GCP infrastructure from volumetric DDoS floodsTelecom NetworksReal-time DDoS detection on backbone routers and ISP networksFinancial ServicesProtecting online banking and trading platforms from service disruptionE-CommercePreventing DDoS attacks during peak shopping periodsHealthcare IoTSecuring medical device networks and hospital management systemsGovernment & DefenceProtecting critical national infrastructure and public service portalsNetwork SOCAutomated alert generation for DDoS events in security operations centresAcademic ResearchBenchmark framework for comparing new DDoS detection techniques


24. Challenges Faced

ChallengeDescriptionResolutionClass ImbalanceMinority attack classes had very few samples, biasing model toward majority classesApplied compute_class_weight with balanced strategyHigh Dimensionality88 raw features created excessive model complexity and longer trainingWOA reduced to 20 most significant featuresNaN/Infinite ValuesSome flow statistics contained undefined values from division-by-zero in CICFlowMeterApplied fillna(0) and removed problematic rowsLabel Range MismatchKeras sparse_categorical_crossentropy requires labels starting at 0, but encoding sometimes started at 1Added y_train -= 1 correction before trainingLSTM ReshapeLSTM requires 3D input (samples, timesteps, features) but data was 2DUsed np.reshape(X, (X.shape[0], 1, X.shape[1]))Colab TimeoutLong training sessions risked Colab GPU disconnectionSaved model checkpoints at regular intervalsTuner ConflictsMultiple Keras Tuner runs to the same directory caused checkpoint corruptionSpecified unique project_name per model typeMemory OverflowLarge batch sizes caused OOM errors on Colab GPUReduced batch size and used gradient accumulation


25. Conclusion

This project successfully demonstrated that the integration of a bio-inspired Whale Optimization Algorithm with an Optimized Bidirectional LSTM network produces a high-performance DDoS attack detection system. Evaluated on the widely used CIC-DDoS2019 benchmark:


The EWOA-LSTM model achieved approximately 94.4% accuracy, surpassing CNN (93.2%) and DNN (92.1%) baselines.
WOA-driven feature selection effectively reduced input dimensionality from 88 to 20 features, lowering computational cost without sacrificing detection performance.
Bidirectional processing of network traffic sequences provided richer contextual representations compared to unidirectional or non-sequential architectures.
Automated hyperparameter tuning via Keras Tuner ensured model configurations were systematically optimised rather than hand-crafted.


The proposed EWOA-LSTM architecture offers a compelling, scalable, and deployable solution for real-time DDoS threat mitigation in modern network environments. The methodology is extensible to other intrusion detection tasks and can be further enhanced with attention mechanisms, real-time streaming data ingestion, and federated deployment for privacy-preserving network security.


26. References (IEEE Format)

[1] S. Mirjalili and A. Lewis, "The Whale Optimization Algorithm," Advances in Engineering Software, vol. 95, pp. 51–67, 2016.

[2] S. Hochreiter and J. Schmidhuber, "Long Short-Term Memory," Neural Computation, vol. 9, no. 8, pp. 1735–1780, Nov. 1997.

[3] I. Sharafaldin, A. H. Lashkari, S. Hakak, and A. A. Ghorbani, "Developing realistic distributed denial of service (DDoS) attack dataset and taxonomy," in Proc. IEEE Int. Conf. Inf. Syst. Secur. Privacy (ICISSP), Prague, 2019, pp. 1–13.

[4] M. Schuster and K. K. Paliwal, "Bidirectional recurrent neural networks," IEEE Trans. Signal Process., vol. 45, no. 11, pp. 2673–2681, Nov. 1997.

[5] L. Yang and A. Shami, "On hyperparameter optimization of machine learning algorithms: Theory and practice," Neurocomputing, vol. 415, pp. 295–316, 2020.

[6] F. A. Aouedi, K. Piamrat, and B. Parrein, "Intelligent traffic classification for real-world networks using deep learning," IEEE Trans. Netw. Service Manag., vol. 19, no. 4, pp. 4225–4239, Dec. 2022.

[7] F. Chollet, Deep Learning with Python, 2nd ed. Manning Publications, 2021.

[8] Y. LeCun, Y. Bengio, and G. Hinton, "Deep learning," Nature, vol. 521, no. 7553, pp. 436–444, May 2015.

[9] A. L. Buczak and E. Guven, "A survey of data mining and machine learning methods for cyber security intrusion detection," IEEE Commun. Surveys Tuts., vol. 18, no. 2, pp. 1153–1176, 2nd Quart. 2016.

[10] M. A. Ferrag, L. Maglaras, A. Ahmim, M. Derdour, and H. Janicke, "RDTIDS: Rules and decision tree-based intrusion detection system for internet-of-things networks," Future Internet, vol. 12, no. 3, p. 44, 2020.
