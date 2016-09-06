# SDK installation

Before starting the installation, please read all the instructions and make sure you've gone through the Prerequisites and recommendations section.

It is recommended to use Composer to install the HiPay Fullservice SDK for PHP.


## Important  
The installation steps are not final.  
For now, the HiPay Fullservice PHP SDK is **not packaged in Packagist**.  
Therefore, you need to add its repository to your composer.json file and run the installation from Composer command.

### How to use Composer

If your project is not based on Composer, you must install it and create a composer.json file in your root project directory.

+ [Composer installation](https://getcomposer.org/doc/00-intro.md)
+ [Composer project setup](https://getcomposer.org/doc/01-basic-usage.md#composer-json-project-setup)

For the next steps, you need a command line interface; all commands are executed in your root project directory.

##### Add new repositories  

  + Run the following command line:

```
$ composer config repositories.101 vcs git@github.com:hipay/hipay-fullservice-sdk-php.git
```

  + Or edit the composer.json file and add new repositories as follows:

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

You can now install the SDK with the following command line:
```
$ composer require hipay/hipay-fullservice-sdk-php dev-master
```
**Note:**  
You can change the branch if you need.  
*E.g.: `composer require hipay/hipay-fullservice-sdk-php dev-develop`*

If no errors are displayed, the module is installed.

# Next step
When you're done with this part, go to the next section: [[Usage]].
