## **Protein Function Prediction Using Deep Learning**

This project explores the application of deep learning methods for protein function prediction from amino acid sequences. The objective is to classify proteins according to their biological functions and Gene Ontology (GO) annotations using sequence-based machine learning approaches.

The project was developed in two stages. First, Convolutional Neural Networks (CNNs) were trained and evaluated on simulated protein datasets containing implanted sequence motifs. Multiple experiments were conducted to investigate the impact of dataset size, class imbalance, learning rate, and dropout on predictive performance.

The developed pipeline was subsequently applied to real human protein sequence data containing Gene Ontology annotations. Protein sequences were encoded and used to train classification models capable of predicting functional labels directly from sequence information.

In addition to CNN-based models, Transformer-based protein language models, including ESM-2 and ProtBERT, were explored through transfer learning and feature extraction techniques. These pretrained models provide biologically meaningful sequence embeddings that can improve protein function prediction performance.
