# House-Item-Predictor
This machine learning project allows a user to type a description of a household item, and the model will try to predict what item the user is describing.

The Jupyter Notebook has all the code needed to both train the models, and to interact with it.
To run the code:
1. Clone the Repo
2. Download all the dependencies in the "requirements.txt" file by running 'pip install -r requirements.txt'  
       - Note: A PyTorch installation that supports a CUDA 13.2 Accelerator is downloaded. If you don't have this accelerator, the model will be trained on the CPU instead of the GPU.
               If you wish to have an accelerator, you need to install the proper PyTorch version that can be found at this link: https://pytorch.org/get-started/locally/
3. Run the whole notebook. It will train the models and show the results of the training. It will also create a new artifacts repository and save the weights of the models there.
4. Run the last cell in the notebook to type your own descriptions and see the results. To stop typing descriptions while this cell is active, type 'quit'
