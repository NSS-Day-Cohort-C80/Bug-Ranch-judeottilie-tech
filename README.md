# Welcome to Bug Wrangler Ranch

This first self-assessment is for you to hone several Core Skills that you need as a software developer.

Taking your time now to be thorough, reflective, patient and curious will give you the foundation to be successful throughout the rest of this course and your career.

If you rush this, or think of it as a test to be "passed", then you will already be on the wrong path.

> 🧨 Make sure you answer the vocabulary and understanding questions at the end of this document before notifying your coaches that you are done with the project

## Description

Slim Jenkins offers a vacation package for people who have always wanted to join a cattle driving team across the American Midwest.

He calls it the **Kansas Slim's Cattle Adventure**.

People join a team of experienced drovers who will train them in the basics of herding cattle and driving them across hundreds of miles to their destination at Old Red's Ranch.

Unfortunately, someone gained access to the code that produces an outline of the adventure to the paying customers, so Slim has hired you to examine and fix the code.

## Learning Objectives

Here are your learning objectives for this self-assessment.

1. Able to use the debugger to step through existing code to discover root causes of bugs.
2. Drawing a sequence diagram for a project.
   > Use the [sequencediagram.org](https://sequencediagram.org/) site to generate your sequence diagram. Make sure you save your work as you go.
3. Demonstrate learning efficiency by researching concepts you haven't seen before using your peers, mentors, and the World Wide Web as resources.
4. Awareness of when you need help, and then seeking it out.

## Example Output

If you are able to fix all of the bugs, you will output similar to what is below. It will not be identical, but similar.

```sh
************************************************
**  K A N S A S   S L I M ' S   C A T T L E   **
************************************************

\|/         (__)
     '------(oo)
       ||   (__)               \|/
       ||w--||     \|/
   \|/
            \|/                     (__)
                             '------(oo)
                               ||   (__)
                               ||w--||     \|/

You will be accompanying 5 drovers as they drive 50 cattle to Old Red's Ranch for grazing

The herd is made of up the following types of cattle:
Ankole-Watusi,Brown Swiss,Brown Swiss,American Angus,Brown Swiss,
Ankina,American Angus,Ankina,Brown Swiss,Ankole-Watusi,Brown Swiss,
Brown Swiss,American Angus,Ankina,Ankole-Watusi,Brown Swiss,Brown Swiss,
Ankina,Brown Swiss,Ankina,Ankole-Watusi,Brown Swiss,Brown Swiss,
Ankole-Watusi,American Angus,Brown Swiss,American Angus,Ankole-Watusi,
Ankole-Watusi,American Angus,Ankina,Ankina,Ankina,Ankole-Watusi,
American Angus,Brown Swiss,American Angus,Brown Swiss,American Angus,
American Angus,Ankina,Brown Swiss,American Angus,Ankina,Brown Swiss,
American Angus,Ankole-Watusi,Ankina,American Angus,Brown Swiss

Here is the team of drovers you will be joining
        * Melvyn Hethron
        * Yancy Gresley
        * Willabella Attarge
        * Ynes Gyenes
        * Farlie Spere


Your journey will take you through the wildness of the American Midwest and across the following terrain
        * forest
        * plain
        * river
        * mountain
```

1. In the **main** module, one of the first lines of code is `const drovers = hireDrovers(cattleToDrive)`. Explain what the value of the `drovers` variable is when that line of code runs.
   > The value of `drovers` variable when the line of code runs is pulling the string hireDrovers(cattleToDrive) which outputs the data for the ID, first name, last name, and gender of each drover when invoked.

2. At the bottom of the main module, you will see the following code - `for (const drover of drovers)`. Explain what the values of both the `drover` and the `drovers` variables are.
   > `for (const drover of drovers)` is a for...of loop. It invokes the array `drovers` which contains the entirety of the data for all drovers, whereas `drover` is one single item including the specific data for that individual drover. 

3. In the **journey** module, there is a `journeyMaker()` function. In that function, there is a variable named `areas` which will have the value of an object. Use your debugger to show what the value of each key is on that object. Use [Loom](https://www.loom.com) to record your session.
   > https://www.loom.com/share/92b0702e338e4f72a73290abde367f43

4. Also in the **journey** module, there is the following code:
   ```js
   for (let forestNumber = 0; forestNumber < areas.forests; forestNumber++) {
      journey.push("forest")
   }
   ```
   Explain this code with your best vocabulary.
   > This code is a for...of loop. The value output determines if the loop continues or stops.`let forestNumber = 0` starts the variable `forestNumber` at 0. `areas.forest` returns a random number. `forestNumber < areas.forests` is a condition that checks the value, if the value of `forestNumber` is less than `areas.forest`, the loop will run. `forestNumber++` adds +1 on to the value of `forestNumber`. `journey.push("forest")` now has 1 forest in the string for `journey` on the `main.js` output. Once the code runs and checks if `forestNumber < areas.forest` comes back as (number=number), the loop will stop. This determines what terrains the `journey = []` function outputs, with this specific loop determining the amount of forests.

5. Explain the value of the `database` variable in the **database** module. Be as comprehensive as possible.
   > The `database` variable in the `**database**` module holds the entire array of data in the database. `const database = { cattleTypes: [], drovers: []}` is all of the information needed to determine the cattle and drover outputs. The `**database**` module is called to the `cattle.js` and `drovers.js` modules with `const { database } = require("./database.js")`. This supplies the variables and information to properly run the functions on each module so the output on `main.js` will be correct. 

6. In the **drovers** module, there is a `hireDrovers()` function. You will notice the following code on that line - `(herdSize)`. What is that defining, and where does it get its value?
   > `herdSize` is an argument that defines the parameter. It holds a value that represents how many cattle there are and it is used to determines how many drovers are needed. The function divides the value of the cattle `herdSize` by 10 and outputs the amount of drovers needed `numberNeeded`.  

const hireDrovers = (herdSize //this would be a number) => {
    const drovers = [] //will eventually output a variable with the amount of drovers and their IDs.
    const allDrovers = database.drovers // pulls the database for the drover information
    const numberNeeded = herdSize / 10 // this is dividing the herdSize by 10 to determine the number needed of drovers
    
    for (let counter = 0; counter < numberNeeded; counter++) { //this is a for...of loop that adds +1 `counter++` to the value of `counter` each time the loop is run. once counter < numberNeeded', the loop stops.
        const randomHerderId = Math.floor(Math.random() * allDrovers.length)
        drovers.push(allDrovers[randomHerderId]) //determines random drover 
    }
    
    return drovers // output 
}

## When You Are Done

After you have answered all the questions above, you need to push all of your code back up to Github. Follow these instructions.

1. Be in the `bug-wrangler-ranch` directory.
2. `git add --all`
3. `git commit -m "Code complete"`
4. `git push origin main`

Then go to the Learning Platform and click the **Self-assessment Complete** button.
