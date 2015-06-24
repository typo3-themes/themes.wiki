The release is done fully automated via github webhooks, that means, that every tag gets released to the  [TYPO3 Extension repository](http://typo3.org/extensions/repository/?id=23&L=0&q=theme).

To achieve that we have use the username ```themes``` which is controlled by _gizzle_ a gitwebhook library by [@namelesscoder](https://github.com/NamelessCoder/typo3-repository-gizzle).

Versioning
----------

__We use semantic versioning to ensure easy upgrading__

Given a version number MAJOR.MINOR.PATCH, increment the:

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

More information about semantic versioning can be found here: http://semver.org/

Draft a Release
---------------

Edit _ext_emconf.php_ and adjust the version entry to the __version number__ you want to release.

![2015-06-24_11-42-04](https://cloud.githubusercontent.com/assets/1185776/8327102/21d64204-1a66-11e5-9500-f55a9bef2a14.png)

Open the releases page in the github repository and create a new release.

![image](https://cloud.githubusercontent.com/assets/1185776/8327118/40d8d478-1a66-11e5-957a-f48404c4a9e1.png)

Set the __tag__ and __title__ to the __version number__ you defined in the _ext_emconf.php_.

![image](https://cloud.githubusercontent.com/assets/1185776/8327151/8187f256-1a66-11e5-9654-f8fa8f8c2c1f.png)


Add the most important changes as short comment to the description field.