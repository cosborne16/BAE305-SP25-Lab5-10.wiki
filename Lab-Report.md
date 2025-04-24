# Laboratory Report for Lab 10 of BAE305 Spring 2024 

# Lab 10– Python and AI: Surrender your Data to our future AI Helpers 

*By: Chloe Osborne*

**Submitted 4/24/2025** 

# Introduction/Summary
The goal of Lab 10 was to explore the integration of Python programming and AI tools for environmental data analysis, which is something I have done and continue to do in my field of engineering. This lab was divided into three major components: analyzing and visualizing water quality station data creating an interactive map, interpreting one and multiple specific water quality variables creating graphs, and developing an interactive Streamlit web app. Using Python libraries such as pandas, matplotlib, and folium, alongside our LLM AI of choice, ChatGPT for myself, for code generation, the lab explored the application of automation and AI in an environmental datasets. This hands-on experience was designed to simulate real-world data workflows, honing in on skills in AI scripted code, data visualization, and app creation within a cloud environment.

# Materials/Testing Equipment 
- Laptop
- GitHub
- Data given by Dr. Jarro

# Test Procedures

**Part 1 – Map It**

In this section, you will use the pandas Python library to access a .csv file downloaded from USGS. 

1. Gather information on the station.csv data from USGS, understanding what the data is and how it is taken. Next, download this file from Canvas and open it in Excel to go over the data, taking note of the numbers and how headings are labeled. If you use a cloud service, you must upload the files to the cloud environment

2. Use your preferred LLM AI to generate a python function that is able to access the database, filter out each name of each individual site and display this information with no repetition

3. Use your preferred LLM AI to create a map that pinpoints the location of every station in the database

**Part 2 – What's Normal**

In this section, you will access a different database containing information on the results of various water quality tests. The goal is to work with a large dataset and extract specific, relevant information. 

1. Follow the same exact steps as above for part 1, step 1, except this USGS file is named narrowresult.csv.

2. Use your preferred LLM AI to generate a python function that is able to access the database, filter out for a specific water quality variable, plotting these results. Each site found above should be represented by a different color with y-axis representing measured values and x-axis representing time. 

3. Ask the LLM AI to modify the code such that you can ask for two characteristics at the same time. 

**Part 3 – Streamlit**

In this section your goal is to develop a Streamlit app that allows the user to upload both databases used in Part 1 and 2, to search for a contaminant in the databases. Once a contaminant has been selected you should be able to define the range of values and dates that you want to show. After modifying the ranges, update the map showing the location of the stations with the contaminant within that range and measured during the time frame. It should also show you a trend over time of the contaminant in all the stations shown. 

 

1. Set up your Streamlit environment by opening your GitHub account and leave the tab open, going to steamlit.io. Next, click the free link on the top right corner to access sign in page and do so with either Google, GitHub, or using your email (Github is easiest when connecting the two accounts). Make sure to authorize Streamlit Community Cloud to access your GitHub account, as well as verifying your email account. Authorize Streamilt’s access again and finish setting up your account. 

2. Switch to the tab of your GitHub account and create a new public repository to store your app code. Under the newly created repository and within the main branch, add/create a new empty file, but name it streamlit_app.py, commit the changes. In Streamlit portal, click create app and select deploy a public app so it can be seen by others. In the Repository field select or type the name of the Repository created for your app, then choose the main branch and select the file you just created as the Main file path. In the App URL field, you can modify the name URL of your future app, change it to something fun! Click deploy. Now you have a finished app created, with double checking URL having the correct name.

3. Edit your app to add the functionalities required. Click the edit button, a pencil icon, and wait for the GitHub code spaces environment to be created. Ask your preferred LLM AI to help you generate the app for streamlit and copy and paste the result under the streamlit_app.py file. You will be able to run the app as soon as it is saved!

4. Debug, debug, debug! Test your app in the simple browser, and be prepared to install the libraries you will use every time you open this code spaces environment.

5. After you have successfully tested your app, add a file named “requirements.txt” to your repository. This file should contain a list of the libraries you need to install, make sure that each library is typed in a separate line, and commit the file. 

# Results

**Part 1 – Map It** 

![image](https://github.com/user-attachments/assets/052fd29c-0bdf-4d8c-b392-f0615a729ac7)

> Picture 1; Table documenting CHAT GTP prompts for Part 1

![image](https://github.com/user-attachments/assets/9e006880-2ea2-40b6-9428-cf1c0c0d9ae9)

> Picture 2; Table documenting CHAT GTP prompts for Part 1

I could not find the link to the interactive map, but Dr. Jarro did use and see it himself during Lab.


**Part 2 – What’s Normal** 

![image](https://github.com/user-attachments/assets/9d9c107c-5ec5-46bc-931e-6b9846449c8c)

> Picture 3; Table documenting CHAT GTP prompts for Part 2

![image](https://github.com/user-attachments/assets/f613e955-4cb9-4a2a-b43a-a8df76018a24)

> Picture 4; Table documenting CHAT GTP prompts for Part 2

![image](https://github.com/user-attachments/assets/cfbf0266-be5d-4f42-8600-32f0bb283fc6)

> Picture 5; Table documenting CHAT GTP prompts for Part 2

![image](https://github.com/user-attachments/assets/3f0bf4a6-f4d9-4978-b08e-d068c421dcb6)

> Picture 6; Table documenting CHAT GTP prompts for Part 2

![image](https://github.com/user-attachments/assets/9f03645c-37a9-413b-9a9f-fc7eff4979c8)

> Picture 7; Table documenting CHAT GTP prompts for Part 2

I did not ever get code spaces to work in creating a one and/or two variable graph. 

**Part 3 – Streamlit**

I did not make it to this part of the lab.

### Discussion of Results

I was able to very quickly complete part 1 of this lab and creating an interactive map that showed the sites without repeating them with multiple data points. Part 2 of the lab took up most of my time, and I was very close, but code spaces was not communicating very well with the code I was providing. With this being said, I did not make it to part 3. 

# Discussion
No discussion questions in this report.

# Conclusion
Lab 10 challenged me to push the boundaries of what I’ve learned about Python so far and explore the use of AI in my specific discipline of BAE, Bioenvironmental Engineering. While I successfully created a filtered, interactive map of station data using folium in Part 1, I encountered many limitations in Part 2 related to GitHub CodeSpaces, which prevented me from being able to create a full graph with either one or two water quality variables shown. Despite the lack of completing the full lab, I gained valuable experience in debugging, dataset filtering, and AI-assisted coding, which is not something I have ever fully dove in to. Though I was unable to implement the full Streamlit app in Part 3, this lab gave me an idea of how I can use AI for future projects, demonstrating the synergy between programming and problem solving in science and engineering.