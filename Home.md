> _From the dawn of time mankind has struggled to find Holy Grail of collaboration between designers and developers..._ 

# Synopsis
This document introduces sample workflows using Git repository `Genesis` _(this is a draft name)_ shared by designers and developers.
Workflows are split by personas which represent different relations towards `Genesis`.
I assumed some simplifications as I have no knowledge how daily routines of designers look like.
I assumed that `Genesis` will contain all components (buttons, inputs, lists etc) required to build an application in SR.
Please follow 'Easy start with Git` steps if you want to play a little with presented workflows.
Directory structure and naming conventions are not a purpose of this document.

# Goal
Gather as much feedback as it possible before starting actual 'Proof of Concept'

# Easy start with Git
1. Create GitHub account: http://github.com
2. Download Git desktop app: https://desktop.github.com
3. Login to the app
4. Clone repository: 
- select `File -> Clone repository`
- as a URL paste: `wjamro/designops-playground`
5. You are good to go!

# Workflows
- [Designer contributor](aaa)
- [Designer consumer](url)
- [Developer contributor](url)
- [Developer consumer](url)

# Designer contributor
> As a `designer contributor`, I would like to actively contribute to `Genesis` introducing new designs for components as well as maintain existing ones.
## Task: Update `button` component with new red border.

### 1. Create a new branch in GitHub app called 'update-button' `Branch -> New Branch...`
<img width="728" alt="screen shot 2018-04-03 at 8 23 08 pm" src="https://user-images.githubusercontent.com/4352707/38267836-e2a92092-377c-11e8-8781-574abf6264ae.png">

### 2. Open `button.sketch` file, change border and save. (notice how all buttons are sketch symbols)
<img width="1065" alt="screen shot 2018-04-03 at 8 26 56 pm" src="https://user-images.githubusercontent.com/4352707/38268033-6961f9d8-377d-11e8-91ac-384ee52de594.png">

### 3. Observe how GitHub app picked up that `button.sketch` file was changed.
<img width="798" alt="screen shot 2018-04-03 at 8 28 22 pm" src="https://user-images.githubusercontent.com/4352707/38268156-ae4af298-377d-11e8-84e5-acad3bff2dcb.png">

### 4. Commit your updates together with a meaningful message
<img width="431" alt="screen shot 2018-04-03 at 8 31 46 pm" src="https://user-images.githubusercontent.com/4352707/38268321-1465a636-377e-11e8-8302-3209fba3c001.png">

### 5. Publish your work to the remote repository `Repository -> Push`
![screen shot 2018-04-04 at 8 54 30 am](https://user-images.githubusercontent.com/4352707/38292906-d9080c56-37e5-11e8-90d5-0d1df3aa6ecb.png)

### 6. Create Pull Request `Branch -> Create Pull Request` ( you should be redirected to web app )
<img width="1396" alt="screen shot 2018-04-03 at 8 39 27 pm" src="https://user-images.githubusercontent.com/4352707/38268742-2acc7a5c-377f-11e8-8fc2-bd539028a876.png">

### Done! 
Now developers should be notified that new Pull Request is ready to review. 
After review and coding your updates from sketch - Pull Request will be merged to master branch and process of releasing a new version of `Genesis` will start.
This new version will be propagated to all SR applications.

# Designer consumer
> As a `designer consumer` I want to use components from `Genesis` to build kick-ass product designs.

## Task: Build submit page using `Genesis`
I assume that you already have Git and Genesis setup on your machine.

### 1. Add components from 'Genesis' `Sketch -> Preferences -> Libraries -> Add Library...`
![screen shot 2018-04-04 at 8 31 54 am](https://user-images.githubusercontent.com/4352707/38292120-d4d69fa6-37e2-11e8-849d-942ddb86a332.png)

### 2. Build stuff using components ( now available as Symbols ) from the added library
![screen shot 2018-04-04 at 8 39 21 am](https://user-images.githubusercontent.com/4352707/38292349-bb1a3e50-37e3-11e8-9224-d56b888dbf49.png)

### 3. Check if any updates to `Genesis` are available. In GitHub app: `Fetch origin` and if any updates are available `Pull changes`
![screen shot 2018-04-04 at 8 45 00 am](https://user-images.githubusercontent.com/4352707/38292585-98400788-37e4-11e8-8a1d-ce8e0258c8f9.png)

### 4. Updates will be automagically handled by Sketch and if any library that was imported to current project contains a symbol that was updated you will see the notification
![screen shot 2018-04-04 at 8 47 31 am](https://user-images.githubusercontent.com/4352707/38292690-ea3c7bc0-37e4-11e8-9d47-7bcd1bc2fe28.png)

### 5. Update symbols in your project
![screen shot 2018-04-04 at 8 48 41 am](https://user-images.githubusercontent.com/4352707/38292716-044b048c-37e5-11e8-9b22-7893410006a1.png)

### 6. Enjoy up to date components :)

# Developer contributor
> As a `developer contributor`, I would like to actively contribute to `Genesis` introducing new code for components as well as maintain existing ones.

I assume that you have already read the stuff above and will skip screenshots.

## Task: 





