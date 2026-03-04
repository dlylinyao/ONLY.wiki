# Welcome to the ONLY wiki!
* **Date:** 19/01/2026
* **Number of hours:** 4
* **Name of team member:** Linyao
* **Brief note on what you worked on:**
1. Team meeting: Project planning and task allocation
2. Worked on Issue #11: cleaned CSV data, merged metadata (Time/Category) with headlines, and verified compatibility with boolean search logic.

* **Date:** 19/01/2026
* **Number of hours:** 1
* **Name of team member:** Oona
* **Brief note on what you worked on:**
1. Team meeting: Project planning and task allocation

* **Date:** 19/01/2026
* **Number of hours:** 1
* **Name of team member:** Yuxin
* **Brief note on what you worked on:**
1. Team meeting: Project planning and task allocation

* **Date:** 21/01/2026
* **Number of hours:** 3
* **Name of team member:** Oona
* **Brief note on what you worked on:**
1. Issue #12, boolean search on our data
2. Issue #15, Extracted urls and their body of text for all titles that we extracted on week1, edited the week1 code and pushed the changes to develop branch. We would essentially only want the summaries but I can't do that for some reason.

* **Date:** 25/01/2026
* **Number of hours:** 5
* **Name of team member:** Yuxin
* **Brief note on what you worked on:**
1. Issue #14, finished the program and ask for input
2. Merged and polished scraper program
3. Reorganized project directory

* **Date:** 26/01/2026
* **Number of hours:** 2
* **Name of team member:** Yuxin
* **Brief note on what you worked on:**
1. Team meeting: Project planning and task allocation
2. Issue #17, implement relevance ranking and cosine similarity

* **Date:** 26/01/2026
* **Number of hours:** 1,5
* **Name of team member:** Oona
* **Brief note on what you worked on:**
1. Team meeting: Project planning and task allocation
2. Wrote instructions for our team for how to use and switch between branches on Git

* **Date:** 31/01/2026
* **Number of hours:** 3
* **Name of team member:** Oona
* **Brief note on what you worked on:**
1. Tried to solve an issue with Numpy/torch installations to make the code with semantic search (made by Yuxin and Linyao) run on my own computer. I was really tired so it took quite a while to figure out.
2. Got started with adding wildcard option to boolean search

* **Date:** 01/02/2026
* **Number of hours:** 2
* **Name of team member:** Oona
* **Brief note on what you worked on:**
1. Finished the wildcard task. (It needs fine-tuning for wildcards inside a word)

* **Date:** 01/02/2026
* **Number of hours:** 2
* **Name of team member:** Yuxin
* **Brief note on what you worked on:**
1. Finalizing the works of this week
2. Improve wildcard search

* **Date:** 26/01/2026
* **Number of hours:** 1
* **Name of team member:** Linyao
* **Brief note on what you worked on:**
1. Team meeting: Project planning and task allocation

* **Date:** 28/01/2026
* **Number of hours:** 3
* **Name of team member:** Linyao
* **Brief note on what you worked on:**
1. #issue 18： Improve the search engine's recall and precision by implementing Stemming nd Multi-word phrases.

* **Date:** 02/02/2026
* **Number of hours:** 1
* **Name of team member:** Linyao
* **Brief note on what you worked on:**
1. Team meeting: Project planning and task allocation

* **Date:** 06/02/2026
* **Number of hours:** 5
* **Name of team member:** Linyao
* **Brief note on what you worked on:**
1. Integrate Flask backend and connect TF-IDF search to web UI #25
- Update Week3_relevance_ranking.py to search_engine_tfidf.py(run test_engine.py to test )
- Update Week4_UI_initial_draft.html and put it in a new folder templates
- Create week4_only_app.py

* **Date:** 02/02/2026
* **Number of hours:** 1
* **Name of team member:** Oona
* **Brief note on what you worked on:**
1. Team meeting, project planning and task allocation. Trying to ssh with vscode.

* **Date:** 04/02/2026
* **Number of hours:** 1
* **Name of team member:** Oona
* **Brief note on what you worked on:**
1. Tried to debug vscode ssh. No success. 

* **Date:** 05/02/2026
* **Number of hours:** 2
* **Name of team member:** Oona
* **Brief note on what you worked on:**
1. Teaching myself how to do a sentiment analysis with a model from HuggingFace. 
2. Trying out different models to see which would fit our project but would be lightweight, because ssh didn't work for me so far.
Faced some issues here as some models I wanted to try didn't load.
3. Debugging some Numpy/Torch installation conflict (again!?), but it didn't solve why some models didn't work.


* **Date:** 06/02/2026
* **Number of hours:** 2
* **Name of team member:** Oona
* **Brief note on what you worked on:**
1. Issue #24, Implemented sentence analysis using distillbert to our data scraper:
- full text of news gets analyzed 
- every article gets either a 1 or 0 based on if their label and score passes the threshold 
- news with 1 go into another "filtered" csv file 
- unfiltered dataset gets still stored 


* **Date:** 02/02/2026
* **Number of hours:** 1
* **Name of team member:** Yuxin
* **Brief note on what you worked on:**
1. Team meeting and project plan.


* **Date:** 07/02/2026
* **Number of hours:** 2
* **Name of team member:** Yuxin
* **Brief note on what you worked on:**
1. #23 Primarily implemented RAG. 
- Progress: Llama was deployed successfully, and generation results need to be evaluated further.


* **Date:** 09/02/2026
* **Number of hours:** 1
* **Name of team member:** Oona
* **Brief note on what you worked on:**
Team meeting and task allocation


* **Date:** 10/02/2026
* **Number of hours:** 1,5
* **Name of team member:** Oona
* **Brief note on what you worked on:**
1. Switched to use the model of the tutorial for our sentiment analysis and edited the scraper program to fit it.
2. To make it easier to see which news are filtered out edited the scraper to also store the filtered out news in a separate file.
3. Looked into our RAG draft to see what kind of definition it would give for topics that do not get filtered out at the moment but might not be appropriate for satire, but I had a issue with ollama I did not manage to fix myself.
4. Opened some further issues about testing and documentation for next week or this week if we have time.


* **Date:** 11/02/2026
* **Number of hours:** 1,5
* **Name of team member:** Oona
* **Brief note on what you worked on:**
1. Completed issue #28
2. Solved the Ollama issue (Yuxin helped me) and tried it out to see if we need to make our sentiment analysis more strict or change the prompt. We do. 

* **Date:** 12/02/2026
* **Number of hours:** 1
* **Name of team member:** Oona
* **Brief note on what you worked on:**
1. Combined Niki's scraper that extracts all categories to our app pipeline.

* **Date:** 09/02/2026
* **Number of hours:** 1
* **Name of team member:** Linyao
* **Brief note on what you worked on:**
Team meeting and task allocation

* **Date:** 15/02/2026
* **Number of hours:** 3
* **Name of team member:** Linyao
* **Brief note on what you worked on:**
- Added search mode dropdown (TF-IDF, Boolean, Semantic) inside the search bar.
- Enabled 'Enter' key support to trigger search.
- Hidden score display in search results for a cleaner look.
- Implemented 24h auto-scrape logic (currently commented out).

* **Date:** 09/02/2026
* **Number of hours:** 1
* **Name of team member:** Yuxin
* **Brief note on what you worked on:**
Team meeting and task allocation

* **Date:** 14/02/2026
* **Number of hours:** 3
* **Name of team member:** Yuxin
* **Brief note on what you worked on:**
- Implemented the topic modeling script

* **Date:** 15/02/2026
* **Number of hours:** 2
* **Name of team member:** Yuxin
* **Brief note on what you worked on:**
- Designed the UI of plotting

* **Date:** 16/02/2026
* **Number of hours:** 1
* **Name of team member:** Linyao
* **Brief note on what you worked on:**
Team meeting and task allocation

* **Date:** 20/02/2026
* **Number of hours:** 3.5
* **Name of team member:** Linyao
* **Brief note on what you worked on:**
Successfully integrated the RAG model and Plotting (topic clustering) modules into the backend.

* **Date:** 21/02/2026
* **Number of hours:** 5
* **Name of team member:** Linyao
* **Brief note on what you worked on:**
1. Data Pipeline Update: Automated the daily news scraping upon system startup and fixed file path issues. Extended the scraping timeframe to 30 days to gather more data for clustering.
2. UI Optimization: Improved the frontend UI design and page transition logic to enhance the overall user experience.
3. Repository Management: Cleaned up the existing codebase by archiving legacy code into an old_main branch, ensuring the main branch only contains clean, runnable, and production-ready app files.
4. Wrote the user instructions

* **Date:** 16/02/2026
* **Number of hours:** 3
* **Name of team member:** Oona
* **Brief note on what you worked on:**
Tried to figure out why week1 scraper logic doesn't work on all categories and why Niki's new scraper does. 

* **Date:** 17/02/2026
* **Number of hours:** 4
* **Name of team member:** Oona
* **Brief note on what you worked on:**
1. Implemented timestamp filtering to our scraper.
2. Prepared our pitch

* **Date:** 22/02/2026
* **Number of hours:** 2
* **Name of team member:** Oona
* **Brief note on what you worked on:**
Wrote a brief introduction to our readme and explained how our scraper and sentiment analysis functions and added sections for all of our features too. Ended up with worst ever git conflict and cloned the repo again because I did't have time to solve it... So that's why my commits show as two users atm...

* **Date:** 21/02/2026
* **Number of hours:** 2
* **Name of team member:** Linyao
* **Brief note on what you worked on:**
1. Wrote how Flask works in our README file
2. Discuss and prepare the presentation 
 
* **Date:** 16/02/2026
* **Number of hours:** 1
* **Name of team member:** Yuxin
* **Brief note on what you worked on:**
- Team meeting and task allocation

* **Date:** 17/02/2026
* **Number of hours:** 2
* **Name of team member:** Yuxin
* **Brief note on what you worked on:**
- Combined plotting to UI

* **Date:** 18/02/2026
* **Number of hours:** 3
* **Name of team member:** Yuxin
* **Brief note on what you worked on:**
- Continued to combine plotting to UI
- Prompt Engineering: Set Esther eggs output for exceptional user inputs

* **Date:** 21/02/2026
* **Number of hours:** 1
* **Name of team member:** Yuxin
* **Brief note on what you worked on:**
- Refined UI layout

* **Date:** 22/02/2026
* **Number of hours:** 2
* **Name of team member:** Yuxin
* **Brief note on what you worked on:**
- Debugging of filename crisis
- Write README: RAG,Plotting and Summary parts
- Prepare for Demo


* **Date:** 23/02/2026
* **Number of hours:** 2
* **Name of team member:** Oona
* **Brief note on what you worked on:**
- Last minute filename debugging for demo and running the app at midnight so that the scraper would be run for the demo.

* **Date:** 24/02/2026
* **Number of hours:** 2
* **Name of team member:** Oona
* **Brief note on what you worked on:**
- Issue 44. Found out that I definitely don't know how to block the user from leaving the page and made a quick fix for this issue. 

* **Date:** 25/02/2026
* **Number of hours:** 2
* **Name of team member:** Oona
* **Brief note on what you worked on:**
- Set up initial structure to our paper 

* **Date:** 26/02/2026
* **Number of hours:** 3
* **Name of team member:** Oona
* **Brief note on what you worked on:**
- Wrote filtering and initial things to intro (was very slow about thinking and I was on the train so 3 hours is how much I used but this was more like 1 hour job)

* **Date:** 28/02/2026
* **Number of hours:** 1
* **Name of team member:** Oona
* **Brief note on what you worked on:**
- Recruited friends to annotate and came up with a title we won't use

* **Date:** 28/02/2026
* **Number of hours:** 2
* **Name of team member:** Oona
* **Brief note on what you worked on:**
- Made evaluation pipeline 

* **Date:** 2/03/2026
* **Number of hours:** 2
* **Name of team member:** Oona
* **Brief note on what you worked on:**
-  Made the no RAG script and connected it to evaluation.py
-  task allocation 

* **Date:** 3/03/2026
* **Number of hours:** 3
* **Name of team member:** Oona
* **Brief note on what you worked on:**
-  Writing, rethinking structure and task allocation

* **Date:** 4/03/2026
* **Number of hours:** 1
* **Name of team member:** Oona
* **Brief note on what you worked on:**
- Troubleshooting section for readme


