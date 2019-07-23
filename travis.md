# Understanding Travis

This page cover briefly how we are using Travis to build and make the push and PR checks on contributions.

One very important thing that will save you time is to understand that Travis has two domains:

travis-ci.org :heavy_multiplication_x: and travis-ci.com :heavy_check_mark: 

You should **always** use travis-ci.com.

If you are seeing weird build issues, please make sure that no one has activated builds on the .org side.
 
# Configuring Travis
The Travis configuration is done with the [.yaml file](https://github.com/wirepas/gateway/blob/master/.travis.yml) located in the root of the repository. If this is your first time using Travis, [please review its introductory documentation](https://docs.travis-ci.com/user/for-beginners/).

Under the configuration file you specify which stages to run, when and what to do in them.

Depending on the environment you pick, Travis will have a set of pre-defined stages and what it does in those, eg, the install stage for a python environment by default executes python setup.py.


# Encrypting secrets
Travis accepts secrets through its web interface or by specifying them under its yaml file. If you wish to create secrets for the file you will need to install the travis client and ensure that you use the --pro flag (as we are using the .com domain).

[Read more on how to make secrets](https://docs.travis-ci.com/user/encryption-keys/#usage)





