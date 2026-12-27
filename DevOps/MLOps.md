**MLOps (machine learning operations)**: 
A set of practices that applies DevOps principles to machine learning so you can **automate, deploy, monitor, and maintain ML models reliably in production.**

Commands:
```
python3 -m venv /root/code/ml-env (To create an python virtual environment)
rm -rf /root/code/m1-env (To remove an python virtual environment)
source /root/code/ml-env/bin/activate (To activate the environment)
(ml-env)pip install numpy pandas scikit-learn matplotlib (To Install the required libraries)
(ml-env)pip freeze > /root/code/requirements.txt (To Save the installed packages to requirements.txt, pip freeze — lists installed Python packages and their versions)
(ml-env)pip list (To Check the installed libraries)
(ml-env)python -c "import numpy, pandas, sklearn, matplotlib; print('All required ML libraries are installed!')" (To Verify the libraries)
```
