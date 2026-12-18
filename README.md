<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:141e30,50:243b55,100:6a11cb&height=230&section=header&text=Deep%20Learning%20Notes&fontSize=56&fontColor=ffffff&animation=twinkling&fontAlignY=38&desc=From%20a%20single%20perceptron%20to%20how%20networks%20learn&descSize=21&descAlignY=62" alt="Deep Learning Notes banner" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=21&duration=2800&pause=800&color=A78BFA&center=true&vCenter=true&width=720&lines=What+is+deep+learning%3F;Perceptron%3A+z+%3D+x%E2%82%81w%E2%82%81+%2B+x%E2%82%82w%E2%82%82+%2B+b;MLP+%C2%B7+CNN+%C2%B7+RNN+%C2%B7+Autoencoder+%C2%B7+GAN;Learning+is+just+a+line+that+keeps+moving" alt="Typing animation"/>

<br/><br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-learning_in_public-success?style=for-the-badge)

**A learning journal, written the way I'd explain it to a friend. Plain language, small examples, and code you can run.**

</div>

---

## 🗺️ The learning path

| # | Notebook | What you'll learn |
|---|---|---|
| 1 | [`1_What_is_deeplearning.ipynb`](1_What_is_deeplearning.ipynb) | Where DL sits inside AI and ML. Representation learning, and why DL needs more data, a GPU and more training time, but predicts fast |
| 2 | [`2_types_of _NN.ipynb`](<2_types_of _NN.ipynb>) | **MLP, CNN, RNN/LSTM, Autoencoders, GANs** and what each is good for |
| 3 | [`3_perceptron.ipynb`](3_perceptron.ipynb) | The building block: inputs, weights, bias and activation (`z = x₁w₁ + x₂w₂ + … + b`) |
| 4 | [`4_how_model_learn.ipynb`](4_how_model_learn.ipynb) | The perceptron trick: start with a random line, nudge it toward misclassified points, and control the step with a learning rate and epochs. Includes code and a plotted decision boundary |
| 5 | [`5_loss_function.ipynb`](5_loss_function.ipynb) | Why the perceptron rule isn't enough, which sets up loss functions *(in progress)* |

## 💡 Highlights

- 🧩 **Feature learning**: in classic ML you hand-pick features (size, whiskers, colour). In DL the network discovers them
- ➕ **Perceptron weight update**: `W_new = W_old + learning_rate × (actual − predicted) × X`
- 🎯 **Decision boundary as a line**: `ax + by + c = 0`, the same idea as high-school geometry
- 🔁 **Epoch**: one full pass over the training data

## 🚀 Run the notebooks

```bash
git clone https://github.com/bluedorsey/DEEP_LEARNING.git
cd DEEP_LEARNING
pip install jupyter numpy matplotlib scikit-learn
jupyter notebook
```

Open the notebooks in order, starting with `1_`.

## 🔭 What's next

- [ ] Loss functions (MSE, binary cross-entropy)
- [ ] Gradient descent and backpropagation
- [ ] Activation functions
- [ ] A first CNN

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6a11cb,50:243b55,100:141e30&height=100&section=footer" alt="footer" width="100%"/>

<sub>Learning in public, one notebook at a time. 🧠</sub>

</div>
