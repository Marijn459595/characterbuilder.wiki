# You analyse (non-functional) requirements, elaborate (architectural) designs and validate them using multiple types of test techniques.

## Multiple types of test techniques

You apply user acceptance testing and stakeholder feedback to validate the quality of the requirements. You evaluate the quality of the design (e.g., by testing or prototyping) taking into account the formulated quality properties like security and performance.

# Evidence

I have done multiple user tests to improve my website. You can read more about these user tests below. Apart from these user tests, I have also done other things to improve the design of my website. I have separated the page into a few details components, allowing the user to collapse and expand these components to clear the page slightly when it gets too cluttered. This will likely not happen as the page is relatively small in size, but this has also been done to future-proof the page for when more information will be added to it, allowing me to maintain the clarity of the page more easily. I also have a download button on the page that downloads your character as a text file to your desktop, allowing you to view it whenever you like. This button has a confirmation tied to it so that you cannot accidentally download the file, as allowing the user to download a file accidentally would mean they would be able not to know they are downloading something and then accidentally having downloaded a virus. This is why it was important to me that there should be some confirmation before starting the download.

## C4 model diagrams

### Level 1: System context diagram

![C4 System Context Diagram](https://github.com/Marijn459595/characterbuilder/assets/78910777/04c44c41-cce8-4252-8fd5-d08dd55c7a13)

The system context diagram shows how a user would use my application. To the user, this is all they would see when interacting with my application.

### Level 2: Container diagram

![C4 Container Diagram](https://github.com/Marijn459595/characterbuilder/assets/78910777/8b92a291-4d4f-4a86-b452-2abf5dd75ce4)

The container diagram shows my application slightly more in-depth. It shows the different services my application consists of, showing more than the user would see when interacting with it. The user would only interact with the single-page application and not notice the underlying API and database.

## User tests

### Romy

- The website doesn't show how many proficiencies you can choose

### Coen

- The website is not clear for someone who doesn't have any experience with Dungeons and Dragons
- The website doesn't tell you how many proficiencies you can choose and what decides the amount
- The website doesn't have a lot of colours

### What I did with the feedback I received

- I added a label showing how many proficiencies you can choose and how many of those you have chosen so far
- I added labels to clarify other parts of the website, like what to do with the stats you have rolled and what decides the number of proficiencies.

### Thom

- It isn't immediately clear how to fill in the stats; drag & drop would be easier
- There is no button to clear all fields and start making a new character
- You can fill in stats you didn't roll
- Add a button for other ways of rolling stats, like point buy or standard array
- Add the stat that decides the skill's modifier to the skill label

### Stefan

- Not immediately clear how to fill in stats
- There is no check that the stats you filled in are the stats you actually rolled for
- You can keep changing anything you want, but you can't reroll stats; this is a good thing

### What I did with the feedback I received

- I added a button for standard array
- I added a button to reload the page, clearing all fields
- I added the name of the corresponding stat to each skill

### What I could do with this feedback in the future

- Add a button and system for point buy
- Make the rolled stats drag & drop-able to the actual stats instead of allowing the user to fill them in manually
- Add a check that the stats you are filling in are the actual stats you rolled