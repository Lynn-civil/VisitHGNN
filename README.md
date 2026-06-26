# VisitHGNN

**Heterogeneous Graph Neural Network for POI Visit-Origin Distribution Prediction**

VisitHGNN predicts, for each **point of interest (POI)**, a probability distribution over
candidate origin **Census Block Groups (CBGs)**—i.e., where the visitors to a POI come from—
using a **heterogeneous graph** that combines **POI** and **CBG** nodes, multiple **POI–POI**
relations, **POI–CBG** membership/proximity edges, and **CBG–CBG** adjacency. The model is
trained with a masked **Kullback–Leibler (KL)** objective over a distance-ranked candidate set.

This repository contains the code accompanying the paper **"VisitHGNN: Heterogeneous Graph
Neural Networks for Modeling Point-of-Interest Visit Patterns"** (under review at
*Applied Intelligence*).
