For this code to work, we have to install the following dependencies. I'll guide you through the process:

[First of all, install python if you don't have it installed](https://www.python.org/downloads/release/python-3128/). At the bottom select the windows installer (64-bit).

Then install tensorflow, a library built by Google for coding and using AI. To do this, open a terminal:
```
pip install tensorflow tensorflow_hub
```
We also need to install other libraries:
- Matplotlib (to display the image and draw the squares)
- numpy (Mathematical library)
- PIL (Python Imaging Library, to work with images)
- six (It's a library that helps with some conversions between python 2 and 3)
```
pip install matplotlib numpy pillow six
```

For using this test environment we'll use VSCode, an IDE (Integrated Development Environment) to open a .ipynb file. These files are used to run code cells instead of an entire file, which allows you to execute parts of the code without the need to run the entire thing.
[Install VSCode](https://code.visualstudio.com/)

Inside VSCode, we need to install two extensions: 
- Python
- Jupyter

To do this, go to the squares logo located top left of the program:

![image](https://github.com/user-attachments/assets/b9aff991-9421-431a-8169-88fc73c690e4)

You need to install:

![image](https://github.com/user-attachments/assets/75e23473-1e28-443a-b90c-e99bf8429ef6)

and 

![image](https://github.com/user-attachments/assets/fbb8d3ee-9a9a-4e25-8d10-de85aea2b840)

Now, we are done installing. Let's open the folder using the File > Open Folder... using the top left menu. When opening it may ask if you trust the folder, just say yes. Once we're inside, open the "main.ipynb" file using the menu on the left and 
