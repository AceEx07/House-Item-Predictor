# House-Item-Predictor
This machine learning project allows a user to type a description of a household item, and the model will try to predict what item the user is describing.

The Jupyter Notebook has all the code needed to both train the models, and to interact with it.
To run the code:

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/House-Item-Predictor.git
cd House-Item-Predictor
```

### 2. Create and Activate a Virtual Environment

**macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows (Command Prompt):**

```cmd
python -m venv venv
venv\Scripts\activate
```

**Windows (PowerShell):**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

> **Note on GPU Acceleration:** The configuration installs a PyTorch build supporting CUDA 13.2. If you do not have a compatible NVIDIA GPU accelerator, training will fall back to your CPU. To install a different PyTorch build tailored to your hardware, visit the [PyTorch Get Started](https://pytorch.org/get-started/locally/) page.

### 4. Run the whole notebook. It will train the models and show the results of the training. It will also create a new artifacts repository and save the weights of the models there.

### 5. Run the last cell in the notebook to type your own descriptions and see the results. To stop typing descriptions while this cell is active, type 'quit'

