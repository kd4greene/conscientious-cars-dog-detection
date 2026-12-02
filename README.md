# Conscientious Cars: Teaching a Self-Driving Car to Spot Dogs

A self-driving car's camera needs to tell, frame by frame, whether there's a **dog** or just **road** ahead. I compared three model families on 1,200 labeled 32 × 32 color images (600 dogs, 600 roads).

📓 [Notebook](dog_vs_road_classifier.ipynb)

## Results
| Model | Accuracy |
|---|---|
| k-nearest neighbors (K tuned over 1–30; best K = 3) | 83.3% |
| Multilayer perceptron (5 architectures) | ~50% (chance) |
| **CNN with dropout, 5 epochs** | **96.3%** |
| Single-block CNN, 70 epochs | 92.9% (100% train: overfit) |

## What I learned
- **Architecture matters more than tuning for images.** Fully connected networks on raw pixels never beat a coin flip; convolutions jumped straight to 96%.
- **Error analysis:** inspected true/false positives and negatives to see where the KNN baseline fails.
- **Overfitting is visible in the curves:** a simpler CNN trained for 70 epochs reached 100% training accuracy while validation accuracy stalled around 93%.

*Written for the Keras 2 API (2020-era Colab); `keras.wrappers.scikit_learn` was removed in later versions.*

**Next step:** the validation curves use the held-out test split, so a separate validation set would give a cleaner estimate.

**Skills:** computer vision · KNN · MLPs · CNNs in Keras · overfitting diagnosis · error analysis

<sub>Built in the Inspirit AI program.</sub>
