# You recognise and take into account cultural differences between project stakeholders and ethical aspects in software development.

## Recognise

Recognition is based on theoretically substantiated awareness of cultural differences and ethical aspects in software engineering.

## Take into account

Adapt your communication, working, and behaviour styles to reflect project stakeholders from different cultures; Address one of the standard Programming Ethical Guidelines (e.g., ACM Code of Ethics and Professional Conduct) in your work.

# Evidence: Cultural Differences

## What is the Hofstede Cultural Difference model?

The Hofstede Cultural Difference model is a framework used to analyse and understand cultural variations across different countries. The model consists of six different dimensions that help explain how values and behaviours differ between cultures.

### Power Distance Index (PDI)

This dimension measures the extent to which less powerful members of a society accept and expect unequal power distribution. High PDI scores indicate a hierarchical society where power is concentrated in the hands of a few, while low scores reflect a more egalitarian distribution of power.

### Individualism vs. Collectivism (IDV)

This dimension focuses on the degree of interdependence between individuals within a society. Individualistic cultures prioritize personal freedom, individual achievement, and autonomy, while collectivistic cultures emphasize group harmony, cooperation, and loyalty.

### Masculinity vs. Femininity (MAS)

This dimension examines the extent to which a society values traditionally "masculine" or "feminine" qualities. Masculine cultures prioritize competition, assertiveness, and material success, whereas feminine cultures emphasize cooperation, modesty, and quality of life.

### Uncertainty Avoidance Index (UAI)

This dimension reflects a society's tolerance for ambiguity, uncertainty, and risk. Cultures with high UAI scores seek stability, structure, and formal rules, while cultures with low scores are more comfortable with uncertainty, change, and ambiguity.

### Long-Term Orientation vs. Short Term Orientation (LTO)

This dimension focuses on a society's time horizon and perspective. Cultures with a long-term orientation emphasize perseverance, thrift, and long-term planning, while short-term oriented cultures prioritize immediate results, respect for traditions, and social obligations.

### Indulgence vs. Restraint (IND)

This dimension explores the extent to which a society allows gratification of basic human desires and impulses. Indulgent cultures tend to value leisure, personal enjoyment, and self-expression, while restrained cultures emphasize social norms, self-control, and suppression of gratification.

## Examples using the Hofstede Cultural Difference model

For about two years, I have worked at an Italian restaurant. This restaurant was a family restaurant. The owners were a couple where the husband "Enzo" was Italian, and the wife "Saskia" was Dutch. Two of their sons "Michele" and "Lorenzo" and a nephew "Sergio" also work at the restaurant, with a third son "Giovanni" sometimes coming in to help when one of them is sick or has other plans. The nephew is entirely Italian, and the children are half-Italian. This means there was much Italian culture in the kitchen. I will use my experience from working there to give some examples of how this model can be applied to discover cultural differences.

### Power Distance Index (PDI)

In the kitchen, it was vital to respect the authority of Sergio and Michele. Saskia and Enzo mostly did the waiting, Sergio did the pizzas, and Michele did the pasta. I mainly helped with the pizzas and was thus under Sergio’s authority. There is a much more equal division of authority in the Netherlands, though I feel it helped make things easier for everyone to have a more apparent hierarchy.

### Individualism vs. Collectivism (IDV)

Italy has a mostly collectivistic culture, and this was also present in the kitchen. For every order, it was more important to get the entire order out to the customer on time than someone getting their part done. If I had nothing to do because the pizzas were still in the oven, I would help Sergio prepare the pizzas for the next order or help do the dishes so that everyone could finish their part on time. The Netherlands has a much more individualistic culture where everyone focuses on their part. The more collectivistic culture worked better in this context, in my opinion.

### Masculinity vs. Femininity (MAS)

This is the first dimension where Italy scores higher than the Netherlands. Where Italy values assertiveness, ambition, and material success, the Netherlands sees more of a balance between these values and the more feminine values. In the kitchen, this wasn’t very noticeable.

### Uncertainty Avoidance Index (UAI)

Italy scores a bit higher on this dimension than the Netherlands, with the Italians generally preferring more structure than the Dutch. The Dutch slightly prefer uncertainty and ambiguity, but the difference isn’t huge. In the kitchen, the work was very structured as the items on the menu hardly ever changed, and there were standard ways to work on completing the orders. Every menu item has its own set time that it takes to complete, so as long as you make sure to put in all of the pizzas at the same time, but for example, make sure calzones go in five minutes earlier, it would all come out at the same time. Sergio would prepare the pizzas in advance and then put them in the oven about ten minutes before the pickup time of the order. Michele would also make sure to prepare the pasta in advance, and then when Sergio put the pizzas in the oven, I would signal Michele to light the fire underneath the pasta so they would be ready at the same time. This way, if Sergio were ever slightly too late with getting the pizzas into the oven, Michele would wait somewhat longer with the pasta so they would still be done simultaneously. Otherwise, the pasta would have cooled down by the time the pizzas finally came out of the oven.

### Long-Term Orientation vs. Short-Term Orientation (LTO)

Italy scores relatively high on this dimension. The Netherlands also leans more towards long-term orientation, but slightly less than Italy. This was also noticeable in the kitchen, ironically in a relatively short term. Instead of getting all of the pizzas into the oven as soon as possible, Sergio would make sure they all go in around the same time so that they all come out at the same time. Sergio would also plan out when to put which pizzas into the oven. When a large order with eight pizzas came in, he would ensure that when the time came for that order to go into the oven, the oven had room for all eight. This would mean that when somebody called to place an order at around the same time as this significant order, he would tell them that that wasn’t going to be possible and off a pick-up time of around five to ten minutes later so that they could adequately keep up with the number of pizzas that would have to be in the oven at the same time.

### Indulgence vs. Restraint (IND)

Italy has a relatively high IND score, indicating a culture that allows for the gratification of desires and impulses. Italian culture places importance on enjoying life, leisure activities, and self-expression. The Netherlands have almost the same IND score, meaning the Dutch and Italian cultures are very similar in this regard. There was always the possibility to make time for a quick smoke when the orders started to come in less frequently at the end of an evening, and we always had fun conversations while working, making it a pleasure to work there.

### Conclusion

In conclusion, I think that the Italian values generally work better in a kitchen environment. The Italians focus more on structure and longevity than the Dutch, which works better in a kitchen because the number of orders/ work can quickly get overwhelming without those values.

# Evidence: Ethics

## Download character file

In my individual project character builder application, when pressing the download character file button, the system automatically downloads the character file to your downloads folder. This is not very secure and means the user could in theory accidentally download a file onto their system when they accidentally click the download button. In order to prevent this, I have added a confirmation popup to the download character file button. I would have preferred to let the use choose a download location and name for the file, but I am unfortunately unable to get this to work. This means there is now the extra step of confirming the download character file, but there is no way to choose what the file will be named and/ or where the file will be downloaded. This confirmation popup is made using the react-confirm-alert library.

## What is ethics in software engineering?

Ethics in software engineering refers to the principles and guidelines that govern the professional conduct of software engineers. It involves considering moral and ethical aspects throughout the software development process. Key areas of focus include respecting user privacy, ensuring transparency and accountability, prioritizing user safety, promoting accessibility and inclusivity, respecting intellectual property rights, engaging in ethical decision-making, and upholding professionalism and integrity. By incorporating ethical practices, software engineers contribute to the creation of technology that aligns with societal values and promotes the well-being of individuals and communities.

## Why is ethics important in software engineering? 

Ethics is vital in software engineering due to its numerous benefits. Firstly, it ensures the responsible handling of user privacy, safeguarding personal data and establishing trust in software systems. Secondly, ethics fosters user safety by identifying and mitigating potential risks, particularly in critical domains like healthcare and transportation. Additionally, ethical practices promote accessibility and inclusivity, enabling software to cater to a diverse range of users. Respecting intellectual property rights and copyright laws encourages fairness and innovation within the industry. Ethical decision-making guides engineers in balancing risks, benefits, and consequences, leading to informed choices that prioritize societal well-being. Upholding professionalism and integrity fosters trust with stakeholders and promotes a positive work environment. By integrating ethics, software engineers contribute to the development of trustworthy technology that benefits individuals and society as a whole.

## What do you have to do as a software engineer to address ethical aspects in your work? 


To address ethical aspects in your work as a software engineer, prioritize user privacy, mitigate potential risks for user safety, design for accessibility and inclusivity, respect intellectual property rights, make ethical decisions by considering impacts, maintain professionalism, and uphold integrity. By taking these actions, you contribute to ethical software development that respects users, promotes safety, and aligns with societal values.

## How do you know that your ethical considerations match with those of other software engineers? 

To ensure that your ethical considerations align with those of other software engineers, it is essential to engage in open communication and collaboration within the software engineering community. Participate in professional forums, conferences, and online communities where ethical discussions occur. Stay updated with industry standards, guidelines, and best practices related to ethics in software engineering. Actively seek feedback from peers, colleagues, and users to gain diverse perspectives. Additionally, familiarize yourself with established codes of ethics, such as those provided by professional organizations like the ACM or IEEE. By actively engaging with the community and staying informed, you can ensure that your ethical considerations are in line with those of other software engineers, fostering a shared understanding of ethical responsibilities in the field.

## Which ethical aspects play a role in your project? 

### Fairness and bias

It is important to pay attention to potential biases and ensure that the character builder application is designed and implemented in a fair and unbiased manner. Algorithms used for generating character attributes, such as race or class suggestions, should not perpetuate stereotypes or discriminate against any particular group of individuals.

### Accessibility and inclusivity

It is important to design and develop the application with accessibility in mind to ensure it can be used by individuals with disabilities. Consider the needs of users with different abilities, including visual impairments, hearing impairments, or motor disabilities, and strive to provide an inclusive experience.

### Intellectual property

Since the application uses third party content, it is important to respect intellectual property rights and avoid any unauthorized use or distribution of copyrighted content. The application must not infringe upon the rights of others, including art assets, character names, or any other protected materials.

## Do you foresee ethical conflicts caused by your software? What kind of?

### The elephant in the room: Use of the word 'race'

The application works within the context of the pre-defined rules for Dungeons & Dragons 5th Edition character creation. In this game, your character has a race. Race is a bit of a hot topic regarding ethics in our current day and age, and even though the application uses fantasy races and not real-world races, there will always be the issue of calling it races.

### Accessibility and user experience

Ethical concerns can arise if the application is not accessible to individuals with disabilities. It's important to consider accessibility guidelines and make efforts to provide an inclusive user experience that accommodates diverse needs.

### Intellectual property rights

Since the software incorporates copyrighted content, in this case game-related materials, ethical conflicts can arise if proper permissions or licenses are not obtained. Respecting intellectual property rights is crucial to avoid legal and ethical issues. As of writing this and creating this application, express permission has been granted by Wizards of the Coast LLC for anyone to use the data in the Player's Handbook in any way.

## Can you do something to avoid or minimize these conflicts? 

### Use of the word 'race'

As Dungeons & Dragons 5th Edition uses the word 'race', there is not much I can do to change this word without making the application confusing to use. In the recent playtests for OneD&D, the next edition of Dungeons & Dragons, the word 'lineage' is being used as a substitute for 'race'.

### Accessibility and user experience

In order to minimize problems with disabilities and other limitations, I have not used any colours in my application. This allows people who are colour-blind to also use the application as normal. Other things that could be improved upon are the ability to read out on-screen text or allowing the user to change the font size, making text larger and thus easier to read.

### Intellectual property rights

As the software incorporates copyrighted content, the allowance Wizard of the Coast LLC has distributed to make use of this content is entirely up to their discretion. This means that they are entirely within their right to change their Open Gaming License (OGL) terms & conditions, disallowing this type of use of the content. Recently, this has been a bit of a hot topic in the Dungeons & Dragons community, as there were plans to change the OGL, but thanks to community backlash Wizards of the Coast LLC backed down and changed their policies to be more lenient, allowing this type of content.