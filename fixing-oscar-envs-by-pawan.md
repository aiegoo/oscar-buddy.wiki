virtualenv oscar
source oscar/bin/activate
python3 setup.py install
pip install -r requirements.txt
pip install -e .[test]
npm install
npm install build