# NetFlow-Classifier-SDN

A system that classifies DNS, Telnet, Ping, Voice, Game, Quake, and Video netflows based on packet and byte information. The network traffic is simulated by the Distributed Internet Traffic Generator (D-ITG) tool within an SDN topology using Mininet and Open vSwitch (OVS). Classification is performed in near real-time using machine learning algorithms including Logistic Regression, K-Means Clustering, K-Nearest Neighbors, SVC, Gaussian NB, and Random Forest Classifier.

## Prerequisites

- D-ITG
- Mininet
- Open vSwitch (OVS)
- Ryu SDN Controller
- Python 3 with `scikit-learn`, `numpy`, and `prettytable`

## Usage

Start Mininet topology:
```bash
sudo mn --topo single,3 --mac --switch ovsk --controller remote
```

Start real-time prediction using a pre-trained algorithm (e.g., Randomforest):
```bash
sudo python3 netflow_classifier.py Randomforest
```

Collect training data:
```bash
sudo python3 netflow_classifier.py train <traffic_type>
```
