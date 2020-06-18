The pipy installation of `chefkoch` provides the latest version on the `master`-branch, but for developement, the installation should happen from within the project folder. Therefore got to the `chefkoch` repsitory and type
```
pip install -e .
```
to install chefkoch from your local repository. To check if chefkoch works, try
```
chef version
```
If this does not work, but 
```
which chef
```
returns something like `home/user/.local/bin/`, your linux installation might not have the PATH variable updated to look into the `~/.local/bin` directory. You can add this folder to PATH by typing
```
nano ~/.bashrc
```
which opens the settings for your current linux user and adding the line
```
export PATH=~/.local/bin:$PATH
```
Save and then, you can try `chef version` again. If this runs without an error, the installation was successful. To make sure, you use the latest (or nearly the latest) version of the repository, try to execute
```
chef read recipe test/recipe.json
```
If this does not work, try pulling from the origin master branch another time and make sure, the branch you are currently on is up to date and that you installed chefkoch using `pip install -e .` instead of `pip install chefkoch`. The command `pip install -e .` also automatically installes all required python packages by executing
```
pip install -r requirements.txt
```
To write the documentation and to run the tests, there are additional packages needed. You can install them with
```
pip install -U -r requirements-dev.txt
```
There are two kinds of tests included in the developement process. The first kind are unit tests/test cases found in the `test` folder. They can be run by
``` 
python3 -m unittest test.test_chefkoch
```
Also, there are contunious integration tests, that protect the master branch from unqualified pushes. They run the makefile and the unit tests. The first complaint will be about code style which you can check with
```
make stylecheck
```
There is a command that fixes all easy code style problems which is
```
make black
```
The documentation of chefkoch uses sphinx which collects the documentation string from the code and fits them into an html page. To collect the doc-strings, use
```
sphinx-apidoc doc chefkoch
```
To write out the collected doc-strings into the html pages, use
```
sphinx-build doc build/doc
```
There will be a
```
make doc
```
command to execute both, but it's currently out of service (fixed soon).