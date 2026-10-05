# Personas

## Table of Contents
- [Scientific and Research Personas](#scientific-and-research-personas)
- [Agricultural Professionals](#agricultural-professionals)
- [Educational Personas](#educational-personas)
- [Casual Users and Hobbyists](#casual-users-and-hobbyists)
- [Maintainers and Developers](#maintainers-and-developers)

## Scientific and Research Personas

### Dr. Sarah Williams

- **Age:** 40
- **Occupation:** Senior Plant Scientist at VentureRadar
- **Background:** Dedicated over 15 years to sustainable agriculture research and data analysis. Born in Sydney, inspired by her horticulturalist parents. Holds a Ph.D. in Plant Biology from the University of Sydney.
- **Needs:** Uses Python programming to analyze plant data, which is troublesome as she must write new code for each objective's analysis system. An intuitive, user-friendly software interface that doesn't require programming skills. The app should be scalable to adapt to various agricultural environments, experimental conditions, or research projects, aligning with her phenomics research goals.

---

## Agricultural Professionals

### Emma - Farm Owner

- **Age:** 45
- **Occupation:** Medium-Scale Farm Owner in California
- **Background:** Specializes in citrus and apple cultivation with a background in agricultural management. Skilled in traditional farming techniques.
- **Needs:** Managing a large farm makes detecting and preventing plant diseases efficiently difficult. Limited network coverage on her farm. A simple, user-friendly app to upload plant photos and receive instant disease detection and treatment recommendations. Prefers offline functionality and clear, actionable solutions over complex explanations to prevent crop losses and maintain yields.

### Ahmed - Agricultural Extension Officer

- **Age:** 50
- **Occupation:** Government Agricultural Extension Officer in Egypt
- **Background:** Works with small-scale farmers to improve productivity and protect crops from diseases. Many farmers in his region lack access to modern technology and struggle with early disease identification.
- **Needs:** An app that works on low-end Android devices and offline due to poor rural internet connectivity. Wants detailed yet accessible guidance on disease identification and treatment, with multilingual support (Arabic, English) and audio explanations for illiterate farmers. Values data storage and later synchronization when online.

### Daniel - Large-Scale Crop Operations Manager

- **Age:** 38
- **Occupation:** Operations Manager at a large-scale commercial farm
- **Background:** Oversees disease monitoring across hundreds of hectares using drone imagery instead of manual field walkthroughs. Coordinates with agronomists to prioritise which areas need on-the-ground follow-up.
- **Needs:** Uploading and checking one leaf at a time is impractical across a large field. Wants to upload a single drone image covering many plants, quickly mark the leaves of interest, and receive a batch report rather than photographing each leaf individually. Needs a clear summary that highlights which leaves or areas of the field require urgent attention. **[Sprint 6 updated]** His team often receives SAM-generated mask files with hundreds of leaves for one drone image, so importing large files and finishing the analysis in minutes rather than hours matters to him. Seasonal staff use the desktop app only occasionally, so the mask editor must explain itself with in-app help rather than training sessions.

---

## Educational Personas

### Jack - Primary School Teacher

- **Age:** 32
- **Occupation:** Primary School Teacher in Sydney, Australia
- **Background:** Teaches children aged 7-10, with a background in environmental studies. Passionate about interactive, practical education.
- **Needs:** An engaging, interactive app to teach students about plant diseases and their ecosystem impact. Wants educational content, interactive disease identification, and simple explanations. Values blending digital tools with hands-on activities like gardening projects and sharing plant health reports with students and colleagues.

---

## Casual Users and Hobbyists

### Alex Johnson - Nature Photographer

- **Age:** 32
- **Occupation:** Freelance Photographer and Avid Traveler
- **Background:** Grew up in Vancouver's lush forests, sparking a fascination with plant adaptations. Has traveled to Costa Rica's rainforests, Switzerland's alpine meadows, and Morocco's deserts. Not formally trained in botany but learns from local experts and shares findings with an online nature enthusiast community.
- **Needs:** An intuitive app for identifying plants, analyzing characteristics, and visualizing environmental conditions. Particularly interested in tools combining thermal imaging analysis with plant data visualization to detect water stress or disease symptoms. Values contributing to scientific research through his plant exploration.

### Li Hua - Urban Gardener

- **Age:** 29
- **Occupation:** Financial Analyst in Shanghai
- **Background:** Enjoys gardening as a hobby, growing flowers and vegetables on his apartment balcony. Recently noticed yellowing tomato leaves, unsure if it's disease or care-related.
- **Needs:** A simple, intuitive app to upload plant photos for quick diagnosis. Prefers clear, non-technical explanations and practical treatment suggestions. Interested in joining an in-app gardening community to connect with other plant enthusiasts.

---

## Maintainers and Developers

**[Sprint 6 new]**

### Maya - Incoming Project Maintainer **[Sprint 6 new]**

- **Age:** 24
- **Occupation:** Student developer joining the PlantDis project for the next semester
- **Background:** Studies computer science and has built Flutter apps before. The project has already passed between two student teams, so she cannot rely on anyone from the earlier teams being available. Develops on Windows, while some teammates use macOS and Linux.
- **Needs:** A README that tells her what the application does, how to install and run it, which inputs it accepts, how its results were validated, and how the code is organised. A test suite that passes on a fresh clone, and automated builds on every supported platform so that a change made on one operating system does not silently break another. Clear records of decisions, risks and account ownership so that she does not have to rediscover them.
