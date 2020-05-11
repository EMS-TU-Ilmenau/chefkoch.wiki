```
pip install -e .
pip install -r requirements.txt
pip install -U -r requirements-dev.txt

cd tests
python3 -m unittest test_chefkoch

make doc
make stylecheck
```