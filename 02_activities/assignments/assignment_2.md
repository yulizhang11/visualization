# Data Visualization

## Assignment 2: Good and Bad Data Visualization

### Requirements:

- Data visualizations are important tools for communication and convincing; we need to be able to evaluate the ways that data are presented in visual form to be critical consumers of information 
- To test your evaluation skills, locate two public data visualizations online, one good and one bad  
    - You can find data visualizations at https://public.tableau.com/app/discover or https://datavizproject.com/, or anywhere else you like! 
- For each visualization (good and bad):  
    - Explain (with reference to material covered up to date, along with readings and other scholarly sources, as needed) why you classified that visualization the way you did.

![alt text](image.png) 
source: https://python-graph-gallery.com/341-python-gapminder-animation/

    ```
    Good Visualization
      Is the visualization pleasing to look at? → Aesthetic
        - Yes, the visual is nice and clean because: 
        - Good title (Global Development at year)
        - Clean and labeled X and Y axes 
        - Good color selection, more neutral color 
        - Scatterplot with enhanced features and animation 

    Does the visualization accurately and honestly present data? → Substantive
        Yes, the visual captures a lot of data
        More than 100 countries being visualized, seems representative of the globe as a whole 
        The size of each dot/bubble is reflective of population size
        The color of each dot is reflective of the country’s continent
        Countries with small population appear very small and draws less attention
        Countries with larger population appear big and capture audience’s attention

    Can we understand what message the maker of the visualization is attempting to
    convey? → Perceptual

    Yes for both the animated and non-animated visuals 
    Enclosure of Gestalt Principle tells us that dots with the same color share a common characteristic (in this case, the same continent) 
    Non-animated visual 
        - Countries with lower GDP per capita had lower life expectancy 
        - Countries with higher GDP per capita had higher life expectancy
        - More countries/dots in the lower left quadrant in year 1952; greater population of the globe has a lower life expectancy 

    Animated visual 
        - Title shows year progressing forward
        - There is a general trend of countries moving towards the upper right quadrant meaning that countries’ GDP per capita is growing and that life expectancy is getting longer as we get to 2006. 
        - Certain countries are moving faster to the upper right quadrant which means their GDP and life expectancy is growing faster 
        - For some countries, the dots gets bigger which means their population is growing 
    ```
    - How could this data visualization have been improved?  
    ```
    I would add a legend for the color scheme of the continents. For example, red is Asia, blue is Europe, etc. 
    Hovering over a single dot brings up information about that country like the US gun killing visualization shown in class. This gives even more information to the audience because you can drill up or down for the visual. I imagine the animated visual was given as part of a presentation so this might be unnecessary. 
    I would create the same visual but without taking into account the population of the countries. That way the countries with smaller population will have the same weight as the countries with larger population and I can see if the general trend still remains true which I suspect it will. 
    ```

![alt text](image-1.png)

      ```
      Bad Visualization
        Is the visualization pleasing to look at? → Aesthetic
            Interesting design with the spiral shape 
            The timeline of the visual from Jan 2020 to Jan 2022 (if we think of it as the x axis) is circular 
            The color scheme is simple 
            Unfamiliar and high cognitive load, not aesthetically pleasing 

        Does the visualization accurately and honestly present data? → Substantive
            While I do not have the actual data that was used to generate this plot, I do believe that this visualization is substantive given that it is from a reputable source The New York Times. I found an article referenced in Wikipedia which put the new COVID cases number at 700K in January 2022  (Bacon, John; Thornton, Claire (9 January 2022). "US averaging 700K new COVID cases per day; Rep. Ocasio-Cortez tests positive: Updates". USA Today. Gannett. Retrieved 10 January 2022.) 
            Another problem for this plot since there is a legend for this plot showing only two extremes 0 and 150K cases. In Jan 2022, the plot is much wider than 150k but how many cases exactly I cannot tell from the plot. 
            Given that the visualization came from the New York Times, this plot probably accompanied an article (the medium through which the plot is conveyed) describing the state of COVID-19 in Jan 2022. 

        Can we understand what message the maker of the visualization is attempting to
        convey? → Perceptual
            I used this plot as an example of my “bad” visualization but it really is not because I can understand what the maker of the visualization is trying to convey which is the spiraling out of control new COVID-19 cases in the United States in Jan 2022. 
            If I had read the article which accompanied the visual, the article might have addressed many of my criticisms. However, as a standalone plot, its message is not easy to grasp and the “spiraling out of control” could be challenged. 
            The maker obviously wants to draw our attention to Jan 2022 where there is a widening or increase in the COVID-19 case number but I also see a similar widening during Jan 2021 and new COVID-19 cases diminished after the peak at Jan 2021. I can see the plot narrow during May and June of 2021. I just feel the plot could have included more information to more strongly convey the dire circumstances which I will discuss further in the following question. 

      ```
    - How could this data visualization have been improved?  
      ```
        I would try a line plot for this visual with time as the x-axis and new COVID-19 case numbers in the y-axis. The y-axis could be scaled like 100, 200, 300 … and that way a reader could tell just by looking at the plot approximately how many news cases at any given time.  A line plot is familiar to any reader and presents a low cognitive load. 
        On top of the line plot, we can add additional statistics because we know with COVID-19, the most important statistic may not be new cases but perhaps hospitalization or deaths. For example, x-axis (timeline) can stay the same and add another line showing the hospitalization resulting from COVID-19. If I can show that hospitalization spikes at the same time as new COVID-19 case numbers rise in Jan 2022, I can more convincingly say COVID-19 is causing many hospitalizations and consuming precious health care resources; therefore, the circumstances are dire or out of control. 
        If I have a line plot, I could also mark at certain points new variants of COVID-19 to give  explanation of recent waves of high case number. 
      ```

- Word count should not exceed (as a maximum) 500 words for each visualization (i.e. 
300 words for your good example and 500 for your bad example)

### Why am I doing this assignment?:

- This assignment ensures active participation in the course, and assesses the learning outcomes
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story

### Rubric:

| Component               | Scoring   | Requirement                                                 |
|-------------------------|-----------|-------------------------------------------------------------|
| Data viz classification and justification | Complete/Incomplete | - Data viz are clearly classified as good or bad<br />- At least three reasons for each classification are provided<br />- Reasoning is supported by course content or scholarly sources |
| Suggested improvements  | Complete/Incomplete | - At least two suggestions for improvement<br />- Suggestions are supported by course content or scholarly sources |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 02/16/2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (assignment_2.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
