### Welcome to the RiTa FAQ!

* [What is RiTa?](#)
* [How do I install RiTa for ...?](http://rednoise.org/rita/quickstart.php)
* [On what platform/language/environment can I use RiTa?](#)
* [Why is it called RiTa?](#)

<br>

### For Developers

* [How to build RiTa from source?](#how-to-build-rita-from-source)
* [How do I build docs?](#how-do-i-build-docs)
* [What is the usual workflow for developers?](#what-is-the-usual-workflow-for-developers)
* [How should I setup my development environment?](#how-should-i-setup-my-development-environment)
* [How do I run the tests?](#how-do-i-run-the-tests)
* [How do I test a new release?](#how-do-i-test-a-new-release)

-----------

#### What is RiTa?

RiTa is a software toolkit for computational or generative literature. It provides tools for artists and writers working with natural language in programmable media. It is free/libre and open-source, and is designed to be simple while still enabling powerful features: context-free grammars, n-grams, conjugation, tokenization, pluralization, feature-analysis (part-of-speech, phonemes, stresses), etc.

#### On what platform/language/environment can I use RiTa?

RiTa is implemented in both Java and JavaScript and runs in a number of popular programming environments including Android, Processing, Node, and p5.js.

#### Why is it called RiTa?
The name comes from the old Norse, meaning to mark, scratch, or scribble.

<!-- Developers -->

-----------

#### How should I setup my development environment?

1. Download and install Eclipse for Java.
1. In the Eclipse menu, select 'File' > 'Import...'
1. In the 'Import Window' select 'Git' > 'Projects from Git', then press Next.
1. Select 'Clone URI' > then Next and copy and paste the 'HTTPS clone URL' https://github.com/dhowe/RiTa.git from RiTa's Github page into the URI field.
1. Press Next to proceed with the default master branch or (optionally) configure the project directory.
1. Press Next and select 'Import existing projects' to finish.
1. Right click on 'pom.xml' from RiTa root directory in Package Explorer panel in Eclipse and select 'Run as' > 'Maven install'.
1. (If you are also working on RiTaJS) In terminal, run `ln -s /path/to/ritajs js` from rita folder. An alias of RiTaJS will be created in your rita folder.
If you have it right, when you build, it should say:
```
[echo] Checking for rita.js...
     [echo] "RiTaJS found..."
include.js:
     [echo] Copying js files ...
```

#### How to build RiTa from source?

1. In the Eclipse menu, select 'Window' > 'Show View' -> 'Ant

1. Click the 'Add buildfile' button to add a buildfile in the newly added Ant panel, and navigate to RiTa/resources/build.xml

1. Click to expand the 'RiTa' menu and reveal the various tasks, then double-click 'build' (or run $ cd RiTa/resources && ant build from the terminal)

1. (Optional) Ignore this step if you are on Mac or step 9a to c if you are on Windows, install ant and use cygwin to run the command `$ cd RiTa/resources && ant build`.

1. When the build is complete, project resources can be found in RiTa/dist

#### How do I build docs?

You can build the docs either by running `$ cd RiTa/resources && ant build` or <br>`$ cd RiTa/resources && ant make.docs`.

#### What is the usual workflow for developers?

##### Working on Known issues  

The most common task is working on a test case in KnownIssues-tests.
(`RiTa/java/rita/test/KnownIssuesTest.java` or `RiTaJS/test/KnownIssues-tests.js`)

In most of the cases, the same issue is valid for both JAVA and JS. You can start fixing the issue either from JAVA or JS, and make sure to make the same changes later to the other one. 

After fixing the issue, please remove the test case from KnownIssues-tests and place it to a proper location in another corresponding test file. 

##### Working on rita dictionary  

Please always change the dictionary in `RiTaJS/src/rita_dict.js`
You can update the changes to JAVA by running `scripts/update-dict.sh` in RiTa

#### How do I run the tests?
- [ ] Step carefully through all 'quickstart' installation [instructions]
(http://rednoise.org/rita/quickstart.php)
- [ ] Go through [WordNet README file](https://github.com/dhowe/RiTa/blob/master/README.WordNet.md)
- [ ] Go through [Android README file](https://github.com/dhowe/RiTa/blob/master/README.android.md)


**Before release**
- Run each of the RiTa [examples](http://rednoise.org/rita/examples.php) on each of the platforms:

_JavaScript_
- [ ] In the browser with dom (Chrome/Firefox)
- [ ] In the browser with browserify (manually update npm module)
- [ ] In the browser with p5.js
- [ ] Test 'Analysis' and 'RandomRhymes' examples with no lexicon, using rita.js, rather than rita-full.js and verify that the correct warning message is shown
 
_Java_
- [ ] In Processing
- [ ] As a standalone Java program (jar)
- [ ] In Processing for Android
- [ ] As a standalone Android app (jar)
(Ignore the example: ReplaceableWriting for Android tests)
  &nbsp; 

_Testing [RiTa website](http://rednoise.org/rita/)_ 

- [ ] Check and fix errors in the console tab of developer tools for each page 
- [ ] Check links (with a [link-checker](https://validator.w3.org/checklink)) and fix any errors  

**Post release**
Pay attention to any error or warning message during the process:
- [ ] Install RiTa via `npm install` and test instructions on npm [README page](https://www.npmjs.com/package/rita#in-nodejs)
- [ ] Test the npm/runkit example here: https://runkit.com/npm/rita 
- [ ] Test RiTa In the browser via `bower install`
- [ ] Test RiTa In the browser via [browserify instructions](https://github.com/dhowe/RiTaJS#with-browserify-and-npm)
- [ ] Download from the library tool within the Processing IDE
- [ ] Check that processing library tool is prompting for update if older rita exists
- [ ] Verify the version # on [RiTa downloads page](http://rednoise.org/rita/download.php)
- [ ] Verify 3 new versions (6 including minified) exist on [RiTa downloads](http://rednoise.org/rita/download.php)
- [ ] Verify the existence and version # of the [RiTa lib on cdnjs](https://cdnjs.com/libraries/rita/)
- [ ] Verify the existence and version # of the [rita.txt file on rednoise](http://rednoise.org/rita/rita.txt)
- [ ] Verify the version # of RiTa in bower.json, package.json
&nbsp;  