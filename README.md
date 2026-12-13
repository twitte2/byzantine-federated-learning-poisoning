# Model Poisoning Attacks on Byzantine-Robust Federated Learning

How well do robust aggregation rules hold up when some clients in a federated
learning system send malicious model updates?

This was a project for an AI Security class. The attack follows Fang et al.,
*Local Model Poisoning Attacks to Byzantine-Robust Federated Learning*
(USENIX Security 2020), as a guideline. It is not an exact replication.

## Setup

- 100 clients, 20 of them compromised, with non-IID data
- Datasets: MNIST and CIFAR-10
- Models: logistic regression, a fully connected network (DNN) and a CNN
- Defenses: Krum, coordinate-wise median, trimmed mean and Bulyan
- Attacks: crafted model poisoning with full and partial knowledge, plus random
  noise and label flipping baselines (baselines on MNIST only)
- 288 training runs, averaged over three random seeds

## Main results

- The crafted attack (full knowledge) raised test error in 23 of 24
  model, dataset and defense combinations.
- Median had the lowest error under attack in all six model and dataset
  combinations.
- Krum had the highest error, both with and without the attack. With the DNN on
  MNIST, its test error rose from 14.3% to 88.7% under attack.
- The noise and label flipping baselines raised error by at most 1.2 points.

These results come from this setup only and are not directly comparable with the
paper's numbers.

## Running the notebook

Open `FL_Byzantine_Poisoning_with_results.ipynb` in Google Colab or Jupyter.
It needs PyTorch, torchvision, NumPy and pandas. A GPU is strongly recommended.

- The datasets download automatically.
- Set `QUICK_TEST = True` to check that everything runs. Those numbers are not
  results.
- A full run trains every configuration from scratch. Checkpoints are saved, so
  an interrupted run resumes where it stopped.
- In Colab, the notebook mounts Google Drive and saves results there.

## Author

Tanner Witte.
