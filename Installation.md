# SDK install

The installation steps are not final.  
For now, HiPay Fullservice SDK PHP is **not packaged in packagist**.  
So, you need to add its repository to your composer.json and run installation from composer command.

### Composer

Enter in your document root directory.

##### Add new Repositories  

  + With command line, run:

```
composer config repositories.101 vcs git@github.com:hipay/hipay-fullservice-sdk-php.git
```

  + Or edit composer.json and add new repositories:

```
"repositories": {
        ...,

        "100": {
            "type": "vcs",
            "url": "git@github.com:hipay/hipay-fullservice-sdk-php.git"
        }
    }

```

##### SDK installation

Now you can install the SDK with command line:
```
composer require hipay/hipay-fullservice-sdk-php dev-master
```
**Note:**  
You can change the branch if you need.  
*Eg. `composer require hipay/hipay-fullservice-sdk-php dev-develop`*

If not errors displayed, the module is installed.

# Next step
When you're done with this part, go to the next section: [[How to]].