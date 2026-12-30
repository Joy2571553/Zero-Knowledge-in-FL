
 Zero Knowledge Proofs & Oblivious Transfer in Federated Learning

 1. Project Overview

This project explores PrivacyPreserving Federated Learning (FL) for ECG Arrhythmia Classification using the ECG5000 dataset.

The project integrates ZeroKnowledge Proofs (ZKP) and Oblivious Transfer (OT) with Federated Averaging (FedAvg).

Zero Knowledge Proofs are used to verify client model updates without revealing individual update values. Oblivious Transfer allows clients to privately select a training profile without revealing their selection to the server.

The main focus is to improve privacy and update verification in distributed healthcare machine learning.

 2. Objectives

 Develop an ECG classification model using a 1DCNN.
 Implement Federated Learning using the FedAvg algorithm.
 Simulate multiple clients with NonIID ECG data.
 Implement ZeroKnowledge Proofs for client update verification.
 Implement 1outof5 Oblivious Transfer.
 Integrate ZKP and OT into the Federated Learning framework.
 Evaluate classification performance and cryptographic overhead.
 Test invalid and malicious client updates.

 3. Methodology

The experimental workflow consists of the following steps:

1. ECG5000 dataset preparation and preprocessing.
2. Distribution of training data among five clients.
3. Creation of NonIID client data settings using Dirichlet distribution.
4. Local model training using a lightweight 1DCNN.
5. Quantisation of client model updates.
6. Generation of ZeroKnowledge Proofs.
7. Serverside verification of client updates.
8. Private profile selection using Oblivious Transfer.
9. Aggregation of accepted client updates using FedAvg.
10. Global model evaluation and performance comparison.

 Federated Averaging (FedAvg)

FedAvg combines locally trained model parameters from participating clients to update a global model.

Clients train locally and send their model updates for aggregation instead of directly sharing their raw training data.

 ZeroKnowledge Proof (ZKP)

The ZKP module uses:

 Pedersen Commitments
 Schnorr ORProofs
 FiatShamir Challenge

The protocol verifies that quantised client update values are within a predefined range without revealing individual values.

 Oblivious Transfer (OT)

A DiffieHellmanbased 1outof5 Oblivious Transfer protocol is implemented.

The receiver privately selects one classemphasis training profile without revealing the selected option to the sender.

 4. Dataset and Model Configuration

 Dataset Information

Parameter	Description
Dataset	ECG5000
Total Samples	5,000
Features	140
Classes	5
Number of Clients	5
Data Distribution	Non-IID
Distribution Method	Dirichlet (α = 0.5)

 Model Configuration

Parameter	Value
Model	Tiny 1D-CNN
Trainable Parameters	389
Federated Algorithm	FedAvg
Communication Rounds	3
Local Epochs	2
Batch Size	64
Learning Rate	0.005
Optimizer	Adam

 5. Experimental Scenarios

The project evaluates different Federated Learning configurations:

Plain FedAvg: Standard federated training without ZKP and OT.

FedAvg + ZKP: Federated training with ZeroKnowledge Proofbased client update verification.

FedAvg + ZKP + OT: Federated training with both ZKP and Oblivious Transfer.

Attacked Scenarios: Additional experiments evaluate the system under malicious client update conditions.

These scenarios help compare model performance, cryptographic overhead, and invalid update rejection.

 6. Results and Visualizations

 6. Results and Visualizations

 1. Accuracy Curve
![Accuracy Curve](accuracy_curve.png)

 2. Client Distribution
![Client Distribution](client_distribution.png)

 3. Confusion Matrices
![Confusion Matrices](confusion_matrices.png)

 4. Final Performance Comparison
![Final Comparison](final_comparison.png)

 5. Macro F1-score Curve
![Macro F1-score](macro_f1_curve.png)


 7. Performance Evaluation

The project evaluates classification performance using the following metrics:

 Accuracy
 Precision
 Recall
 Macro F1score
 Weighted F1score
 Confusion Matrix

 Classification Results

The following results were obtained from the final communication round.

Configuration	Accuracy	Macro F1	Weighted F1
Plain FedAvg	90.67%	37.23%	87.75%
FedAvg + ZKP	90.40%	37.11%	87.48%
FedAvg + ZKP + OT	90.40%	37.11%	87.48%
Plain FedAvg (attacked)	1.07%	1.06%	0.17%
FedAvg + ZKP (attacked)	89.87%	39.25%	87.48%




 8. Cryptographic Overhead Evaluation

The project evaluates the computational and communication overhead of the implemented cryptographic protocols.

The evaluation includes:

 ZKP proof generation time
 ZKP verification time
 Proof size
 OT transfer time
 OT communication overhead
 Clipped update percentage

 Cryptographic Overhead Results

Method	Proof Generation (s/client)	Verification (s/client)	Proof Size (MB/client)
Plain FedAvg	0.000	0.000	0.000
FedAvg + ZKP	2.825	5.889	2.689
FedAvg + ZKP + OT	2.554	5.313	2.689
FedAvg + ZKP (attacked)	2.606	4.223	2.689

 OT Communication Overhead

 Transfer Time: 6.35 ms/client
 Transfer Size: 0.85 KB/client

 9. Security and Attack Evaluation

The project tests different invalid and malicious update scenarios.

Attack/Test Case	Trials	Rejected	Rejection Rate
Valid update	10	0	0%
Out-of-bound value	10	10	100%
Forged response	10	10	100%
Changed commitment	10	10	100%
Replayed proof	10	10	100%
Share differs from commitment	10	10	100%
In-bound poisoning (sign flip)	10	0	0%

The results show that the ZKP mechanism successfully rejects the tested invalid updates.

However, inbound poisoning is not rejected because a range proof verifies the permitted update range, not whether the update is honest or correctly trained.


 10. Security Considerations and Limitations

•	The cryptographic design relies on discrete logarithm and DiffieHellman assumptions.
•	Hash functions are modelled as random oracles.
•	The server is assumed to be honestbutcurious and does not collude with clients.
•	Secure communication channels and authentic public keys are assumed.
•	There is no dropout recovery after pairwise masking.
•	Colluding clients can weaken privacy.
•	Differential Privacy (DP) is not implemented.
•	Range proofs cannot detect all malicious updates.
•	Client sizes are public and selfreported.
•	All clients and the server are simulated in one process.
•	The implementation is an academic prototype, not productionready.
•	ECG5000 beats come from one patient, so these results do not establish generalisation to new patients.

 11. Repository Structure


├── README.md
├── Zero Knowledge in FL.ipynb
├── client_distribution.png
├── accuracy_curve.png
├── confusion_matrices.png
├── macro_f1_curve.png
├── final_comparison.png
├── overhead.png
    

 12. Technologies Used

 Python
 Google Colab
 Jupyter Notebook
 PyTorch
 NumPy
 Pandas
 Matplotlib
 Scikitlearn
 gmpy2

 13. Conclusion

This project investigates the integration of ZeroKnowledge Proofs and Oblivious Transfer into Federated Learning for ECG classification. The experimental results show that the ZKP based framework maintained classification performance close to Plain FedAvg while rejecting the tested invalid updates.The OT module provides a mechanism for private selection of training profiles. The experiments also demonstrate the computational and communication overhead associated with cryptographic techniques.

Overall, this project highlights the potential of combining privacy preserving cryptographic methods with Federated Learning for distributed healthcare AI applications.



 Prepared by: Ashikur Rahman

Program: MSc in ICT, KUET

