Welcome to the plantdis wiki!
# Plantdis Report

The following is a report template to help your team successfully provide all the details necessary for your report in a structured and organised manner. Please give a straightforward and concise report that best demonstrates your project. Note that a good report will give a better impression of your project to the reviewers.

Note that you should have removed ALL TEMPLATE/INSTRUCTION textes in your submission (like the current sentence), otherwise it hampers the professionality in your documentation.

*Here are some tips to write a good report:*

* `Bullet points` are allowed and strongly encouraged for this report. Try to summarise and list the highlights of your project (rather than give long paragraphs).*

* *Try to create `diagrams` for parts that could greatly benefit from it.*

* *Try to make your report `well structured`, which is easier for the reviewers to capture the necessary information.*

*We give instructions enclosed in square brackets [...] and examples for each sections to demonstrate what are expected for your project report. Note that they only provide part of the skeleton and your description should be more content-rich. Quick references about markdown by [CommonMark](https://commonmark.org/help/)*

## Table of Contents

1. [Team Members and Roles](#team-members-and-roles)
2. [Application Description](#application-description)
3. [Application Design and Decisions](#application-design-and-decisions)
4. [Implemented Features](#implemented-features)
5. [Team Meetings](#team-meetings)

## Administrative

*Instruction: please place the CORRECT link to your firebase repository here (with comp21006442@gmail.com added as an Editor)*

- Firebase Repository Link: <insert-link-to-firebase-repository OR write "I do not use Firebase"> // TODO
   - Confirm: [ ] I have already added comp21006442@gmail.com as a Editor to the Firebase project prior to due date.
- Two user accounts for markers' access are usable on the app's APK (do not change the username and password unless there are exceptional circumstances. Note that they are not real e-mail addresses in use):
   - Username: comp2100@anu.edu.au	Password: comp2100 [ ] // TODO: check if done
   - Username: comp6442@anu.edu.au	Password: comp6442 [ ] // TODO: check if done

## Team Members and Roles
The key area(s) of responsibilities for each member

| UID   |  Name  |   Role |
|:------|:------:|-------:|
| u7439262 | Zezhou Wang | Machine Learning Developer |
| [uid] | [name] | [role] |
| [uid] | [name] | [role] |
| [uid] | [name] | [role] |


## Application Description

The PlantDis application is an innovative mobile tool designed to facilitate the rapid and convenient diagnosis of plant leaf health. Developed with the support of the Australian Plant Phenomics Network (APPN), this project builds upon the extensive expertise of the Plant Phenomics Group at the Australian National University (ANU). By utilizing advanced machine learning techniques, the app enables users to capture leaf images and receive immediate, accurate diagnostic results, providing valuable insights into the health status of plants.

Positioned at the forefront of plant phenomics, bioinformatics, and data visualization, the PlantDis application offers a cutting-edge approach to plant health assessment. It is designed to be a crucial tool for a variety of users, including farmers, agricultural laboratories, botanical research facilities, and educational institutions. This application will help users monitor plant health, identify issues early, and improve agricultural productivity by enabling better decision-making in crop management and research.

The PlantDis app aligns with the APPN's mission to support groundbreaking research in plant science and foster the development of open-source, high-throughput phenomics infrastructure. By contributing to the creation of open data sets, the application will support plant science researchers both nationally and internationally, advancing the field of plant phenomics and improving our understanding of plant health and agricultural systems.

### Problem Statement

*[Problem statement that defines the purpose of your App]*


### Application Use Cases and/or Examples


Persona 1 

Dr. Sarah Williams, age 40, is a senior plant scientist at VentureRadar. She has dedicated over 15 years to sustainable agriculture research and data analysis. Sarah was born in Sydney, where her interest in plants was inspired by her parents, both of whom were horticulturalists. After completing her Ph.D. in Plant Biology at the University of Sydney, she joined VentureRadar to advance her career in plant phenomics research. 
In her job, she always need to use python programming to analyze the data from planet which make her trouble because when objective started, she need write new code aimed analysis system for that. And our app which focuses on developing an intuitive and user-friendly software interface that enables researchers without programming backgrounds to use it with ease. Additionally, it features a high level of scalability, allowing it to be easily adapted to different agricultural environments, experimental conditions, or research projects precisely meets the needs of researchers. 

Persona 2 

Alex Johnson, 32, is a freelance photographer and avid traveler with a deep curiosity about plants. Growing up in Vancouver’s lush forests sparked his fascination with plant adaptations. His travels have taken him to Costa Rica’s rainforests, Switzerland’s alpine meadows, and Morocco’s deserts. 
While not formally trained in botany, Alex actively engages with local experts to expand his knowledge. He documents rare plant species and shares his findings with an online community of nature enthusiasts. 
As a tech-savvy traveler, Alex values intuitive apps that help identify plants, analyze characteristics, and visualize environmental conditions. He’s particularly interested in tools that combine thermal imaging analysis with plant data visualization to reveal insights like water stress or disease symptoms. 
For Alex, a user-friendly app that enhances plant exploration while allowing him to contribute to scientific research would be invaluable. His curiosity drives him to seek tools that connect his passion for travel with a deeper understanding of the natural world. 

Persona 3 

Emma, age 45, is a medium-scale farm owner in California, specializing in citrus and apple cultivation. She studied agricultural management and is skilled in traditional farming techniques. 
She manages a large farm, which makes it challenging to detect and prevent plant diseases efficiently. Although she is proficient in using a smartphone, she prefers simple and user-friendly applications. She wants to take pictures of her plants, upload them, and receive instant disease detection results along with treatment recommendations. 
Emma prefers offline functionality, as network coverage on her farm is unreliable. She wants clear, actionable solutions rather than complex technical explanations. The ability to prevent losses and maintain high crop yields is her top priority. 

Persona 4 

Jack, age 32, is a primary school teacher in Sydney, Australia. He teaches children aged 7-10 and is passionate about interactive and practical education. He has a background in environmental studies and enjoys incorporating real-world applications into his lessons. 
He wants to teach his students how to identify plant diseases and understand their impact on ecosystems. He looks for engaging and interactive tools that simplify scientific concepts for young children. He prefers an app that provides educational content, interactive plant disease identification, and easy-to-understand explanations for students. 
Jack values a blended learning approach, combining digital tools with hands-on activities like school gardening projects. The ability to share plant health reports with students and colleagues would also be beneficial. 

Persona 5 

Li Hua, age 29, is a financial analyst living in Shanghai. Gardening is his favorite hobby, and he grows flowers and vegetables on his apartment balcony. 
Recently, he noticed that the leaves of his tomato plants were turning yellow, and he is unsure whether this is due to disease or improper care. He is comfortable using mobile apps but lacks expertise in plant pathology. 
Li Hua wants a simple, intuitive app where he can upload a photo of his plants and quickly get a diagnosis. He prefers clear, non-technical explanations and practical treatment suggestions. He is also interested in joining a gardening community within the app to exchange experiences with other plant lovers. 

Persona 6 

Ahmed, age 50, is a government agricultural extension officer in Egypt. He works closely with small-scale farmers, helping them improve productivity and protect their crops from diseases. 
Many farmers in his region have limited access to modern technology and often struggle to identify plant diseases early. Ahmed needs a tool that works on low-end Android devices and functions offline due to poor internet connectivity in rural areas. 
He prefers an app that provides detailed yet accessible guidance on plant disease identification and treatment. Multilingual support (Arabic, English) and audio explanations would help him assist farmers who may not be literate. He also values the ability to store data and synchronize it later when online. 

<hr> 


### Basic Features
1. [LogIn]. Description of the feature ... (easy)
   * Code: [Class X, methods Z, Y](https://gitlab.cecs.anu.edu.au/comp2100/group-project/ga-23s2/-/blob/main/items/media/_examples/Dummy.java#L22-43) and Class Y, ...
   * Description of feature: ... <br>
   * Description of your implementation: ... <br>

2. [DataFiles]. Description  ... ... (...)
   * Code to the Data File [users_interaction.json](link-to-file), [search-queries.xml](link-to-file), ...
   * Link to the Firebase repo: ...

3. ...
   <br>

### Custom Features
Feature Category: Privacy <br>
1. [Privacy-Request]. Description of the feature  (easy)
   * Code: [Class X, methods Z, Y](https://gitlab.cecs.anu.edu.au/comp2100/group-project/ga-23s2/-/blob/main/items/media/_examples/Dummy.java#L22-43) and Class Y, ...
   * Description of your implementation: ... <br>
     <br>

2. [Privacy-Block]. Description ... ... (medium)
   ... ...
   <br><br>

Feature Category: Firebase Integration <br>
3. [FB-Auth] Description of the feature (easy)
   * Code: [Class X, entire file](https://gitlab.cecs.anu.edu.au/comp2100/group-project/ga-23s2/-/blob/main/items/media/_examples/Dummy.java#L22-43) and Class Y, ...
   * [Class B](../src/path/to/class/file.java#L30-85): methods A, B, C, lines of code: 30 to 85
   * Description of your implementation: ... <br>

<hr>

### Surprise Feature

*Instructions:*
- If implemented, explain how your solution addresses the task (any detail requirements will be released with the surprise feature specifications).
- State that "Surprise feature is not implemented" otherwise.

<br> <hr>


## Team Management

### week 4 meeting summary
1.Start of the Day Team Meeting (11:00 – 12:00):Most team members are still facing issues with environmental setup (Docker, Flutter), particularly with the .gradle version and deprecated methods in Flutter.

2.Tutor Meeting (12:50 – 13:15):Lisi Chen explained the concepts related to milestones, issues, and answered team questions.
She emphasized attendance criteria and outlined the current Sprint deliverables: First, create user stories and personas without rushing.

3.Client Meeting (13:30 – 15:30):A more thorough introduction to the project was provided, with a focus on achieving significant progress each week.
In-depth discussions about the milestones for this semester, which were then created on GitHub:
Detection Model
Segmentation Model
UI/UX Design
Flutter-Firebase Integration
Data Annotation and Collection
Flutter-Model Integration
Specific tasks were assigned to each team member via GitHub, linking them to corresponding milestones.

4.End of the Day Team Meeting (16:30 – 17:00):The content of the meetings with the tutor and clients was summarized.
GitHub issues were created for completing user stories and personas, with tasks assigned to team members.
Team members understood the tasks they need to work on next.



<hr>

