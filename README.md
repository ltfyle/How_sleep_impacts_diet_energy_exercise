# How Does Sleep Affect Exercise, Energy, and Diet?

![Overview of nightly sleep windows with a heatmap of walk, energy, and eat](images/overview.png)
*Two months of nightly sleep windows (top) with daily walk, energy, and diet levels (bottom).*

A personal data visualization project tracking my own sleep, exercise, energy, and diet over two months, analyzed in Python (pandas, Matplotlib) in Google Colab.

This project was originally intended to study the effects of exercise on sleep, diet, and energy. I chose it because during the semester I struggled to maintain healthy habits, and I was curious about which steps I could take to support my health next semester. Over time, I began to suspect that the driving factor was sleep, so the project shifted to answering a different question: **what effect does sleep have on diet, energy, and exercise?** I expected to find that most nights I wasn't getting enough sleep, and that this was affecting my diet, energy levels, and motivation to exercise.

**Main finding:** a moderate negative correlation between bedtime and energy (Spearman r = −0.42, p = 0.001, 95% CI [−0.61, −0.18]). Later bedtimes went with lower energy the next day.

## Contents

| File | Description |
|---|---|
| [`Project_Visualization.ipynb`](./Project_Visualization.ipynb) | Full analysis notebook: data cleaning, plots, Spearman correlations, time series decomposition |
| [`Project_Data.csv`](./Project_Data.csv) | The raw dataset (62 daily observations) |
| [`images/`](./images) | Exported figures used in this README |

---

## Data Collection and Dataset Description

Data were collected from October 8 to December 8, giving a total of **62 observations**. A total of 8 attributes were collected, but only five were used.

### Attributes used
- **Bedtime:** previous night's bedtime
- **Wakeup:** time of wakeup
- **Walk:** 1 = did not walk, 2 = walked in the evening, 3 = walked in the morning
- **Energy:** 1 = low, 2 = moderate, 3 = high
- **Eat:** 1 = poor eating habits, 2 = average diet, 3 = healthy diet

### Attributes excluded
- **Morning_Scroll** and **Evening_Scroll:** time spent doomscrolling in the morning and at bedtime. Dropped because of difficulty judging times.
- **Outdoor:** time I left the house to go to school or study, meant as a proxy for procrastination. Dropped because I began to stay home to study, so it was no longer useful.

### Collection methods
Data were recorded in my notes app and transferred to Google Sheets every few days. The final dataset was loaded into a pandas DataFrame for analysis.

### Calculated fields
`bedtime_hr` and `wakeup_hr` were derived from Bedtime and Wakeup to make graphing easier:
- Times are converted to 24-hour format.
- Minutes are converted to fractions, e.g. 16:30 becomes 16.5.
- For `bedtime_hr`, bedtimes at midnight or later have 24 hours added, e.g. 1:30 AM becomes 25.5.
- `sleep_hr`, total sleep per night, is calculated as `(wakeup_hr + 24) − bedtime_hr`.

## Analytical Methods
- **Visual exploratory analysis:** spotting patterns and generating questions.
- **Distributions:** box plots and summary statistics (IQR) to compare spread across the time variables, and a stacked bar chart to compare the distributions of walk, energy, and eat. This step helped explain the findings from the Spearman correlation.
- **Spearman correlation:** used to determine the strength of relationships between variables once exploration had been done.
- **Time series decomposition:** done for `bedtime_hr`. Comparing the weekly seasonal component to the residual showed that further results were unlikely to come from splitting the data by day of the week.

## Tools & Technologies
- Data stored in Google Sheets and analyzed with pandas and Matplotlib in Google Colab.
- Code was generated using Claude (see [References](#references)).

---

## 1. Overview: Sleep Windows and Daily Habits

*The overview chart is shown at the top of this README.*

### Purpose
This plot serves as an overview of the data, so the viewer can see both the overall trend and the finer details in one place.

### Design
- **Plot choice, ranged bar chart:** shows sleep windows over time, which also encodes bedtime and wakeup time.
- **Plot choice, heatmap:** a dot plot was also considered, but the heatmap was the most compact way to display the categorical data. It worked well because there were only three categorical variables, all on the same rough scale from 1 = "bad" to 3 = "great."
- **Colors:** the blue palette draws the eye to the sleep data, which has more emphasis at this stage.
  - The darkest colors in both charts are the levels I want to emphasize: sleep under 7 hours, and categorical variables at level 3.
  - Colorblind and printer friendly.
- **Gridlines:** when testing the chart, it was hard to line up the categorical and sleep data without them.
  - Horizontal: solid lines every two hours, dashed every other hour.
  - Vertical: connect each sleep window with its heatmap column. Bolder than the horizontal gridlines because they are more critical.
- **Dots:** bedtime is solid and wakeup time is hollow, to distinguish the two.

### Findings
- Bedtimes appear more varied than wakeup times.
- Though bedtimes are after midnight most nights (average 1:30 AM), most nights have 7+ hours of sleep.
- Walk is overwhelmingly dominated by level 1 (no walk), so there is likely too little variation to detect a pattern. That does not mean there is no real relationship.
- Despite late bedtimes, hours slept, energy, and diet are better than expected. This raised the question of whether bedtime or total hours slept correlates more strongly with the categorical data.

## 2. Distributions of Bedtime, Wakeup, and Hours Slept

![Box plots with strip plots for bedtime, wakeup time, and hours slept](images/distributions_boxplots.png)

### Purpose
Shows the distributions of bedtime (`bedtime_hr`), wakeup time (`wakeup_hr`), and hours slept (`sleep_hr`), and gives context for the Spearman correlations later on.

### Design
- **Plot choice, box plot + strip plot:**
  - The strip plot shows every observation, so clusters and outliers are easy to spot.
  - The box plot summarizes the median, quartiles, and range.
  - Together, they show both the summary and the raw data, making skew and clustering easy to see.
- **Colors:** one colorblind-friendly blue for all three charts. Color encoding wasn't needed because the data is already separated into three charts.
- **Y-axis ranges:** the windows differ but all span the same 12 hours, so the scales can be compared directly.

### Findings
- Time slept is consistently between about 6 and 13 hours (a range of about 7 hours). Bedtimes range from about 8:45 PM to 6:00 AM (about 9.25 hours). Wakeup, excluding outliers, ranges from about 7:45 AM to 1:00 PM (about 5.25 hours), or about 7.25 hours including outliers.
- Wakeup time and hours slept are both slightly positively skewed, with means greater than medians.
- Based on these distributions alone, bedtime looks more likely than hours slept to show strong relationships, because its distribution is wider (IQR ~3 hrs vs. ~2 hrs), leaving more room for a pattern to emerge.

## 3. Makeup of Walk, Energy, and Eat

![Stacked bar chart of walk, energy, and eat by level](images/categorical_stacked_bar.png)

### Purpose
Shows the makeup of each categorical variable.

### Design
- **Plot choice, stacked bar chart:** the visual task is comparing makeup across variables with the same levels, which a stacked bar chart is well suited to.
- **Colors:** a sequential palette because the data is ordinal. Also colorblind and printer friendly.
- **Number labels:** make it easier to compare categories of similar size.

### Findings
| Variable | Level 1 | Level 2 | Level 3 |
|---|---|---|---|
| Walk | 70.5% | 19.7% | 9.8% |
| Energy | 29.5% | 32.8% | 37.7% |
| Eat | 42.6% | 27.9% | 29.5% |

This confirms that walk is unbalanced, with only 29.5% of the data in levels 2 or 3. Eat is slightly unbalanced but within normal variation. Energy is roughly evenly split.

## 4. Spearman Correlations

![Forest plot of Spearman correlations with 95% confidence intervals](images/spearman_forest_plot.png)

### Purpose
Displays the Spearman correlation scores visually, for easy comparison.

### Design
- **Plot choice, forest plot:** efficient for comparing multiple confidence intervals.
- **Color and shape:**
  - Color: a two-color palette groups the correlations belonging to each continuous variable (bedtime vs. hours slept).
  - Shape: distinguishes the categorical variables.
  - Together, they guide the eye first to the trend across sleep and bedtime, then to direct comparisons between categorical variables.
- **Y-axis:** since the information is encoded by shape and color, y-axis labels would be redundant.
- **Vertical line:** marks r = 0. Intervals that cross it are not significant at the 0.05 level.

### Findings
- Overall, bedtime has stronger relationships with all three categories than hours slept does, though the only significant relationship was between bedtime and energy.
- Bedtime and energy show a **moderate negative relationship** (r = −0.42, p = 0.001, 95% CI [−0.61, −0.18]).

## Time Series Decomposition (Bedtime)

![Additive time series decomposition of bedtime](images/bedtime_decomposition.png)

Comparing the weekly seasonal component to the residual showed that splitting the data by day of the week was unlikely to reveal further results.

---

## Overall Findings
- The data supports a **moderate correlation between late bedtimes and low energy** (r = −0.42).
- **Limitation:** there isn't enough variation to study the effects of an early bedtime or of less sleep. Bedtimes had a wide range, but the mean was 1:30 AM with an IQR of about 12:00 AM to 3:00 AM, and only three points before 10:00 PM. For sleep, the mean was 9 hours with an IQR of about 8 to 10 hours.
- There wasn't enough data to study connections with exercise at all, since walk was heavily unbalanced, with 70% of the data in one category.
- Overall, the data cannot rule out relationships between bedtime and exercise or diet, or between hours slept and any of the variables. The relationship between bedtime and energy may also be stronger than measured, since early bedtimes were never really tested.

## Reflections

### Strategy
I used one overview plot to show the breadth of the data, and several supporting plots to add depth and context. For this data, I think that was the right choice, because the data was simple: the continuous variables were directly comparable with each other, and the ordinal variables shared a scale.

### Plots
- **Overview chart:** I traded more ink for greater clarity. I added major and minor horizontal gridlines, and guidelines connecting the bars to the heatmap. This reduces the data-ink ratio, but the horizontal lines make specific times easier to read, and the vertical lines make it easier to connect bars to the heatmap and dates. When printed, though, they were not as clear as I had hoped.
- **Bar chart:** I chose a stacked bar chart over three separate bar charts organized by level. This made comparing overall makeup easy by compressing the data, but made comparing individual levels harder because of the floating baseline. The number labels mitigated some of this, but the comparisons were less automatic than with the alternative.
- **Others:** for the box plots and the forest plot, I made less controversial choices, and I think they do what they're supposed to do.

### Data
- **Variables:** eat and energy were subjective, with level 2 based on my own average. Going back, I would explore a more objective way to record them.
- **Collection:** I entered data by hand into a notes app and later into a spreadsheet. A more automatic method, like a sleep tracker and a fitness app for diet, energy, and exercise, would likely have been better.
- These limitations affect the accuracy of the data. Stronger relationships might have been found with more objective variables and a more rigorous collection process.

### Final reflections
Data quality plays a big role in how useful the final analysis is. With more variation, more patterns would likely have been detected. It was disappointing that exercise wasn't useful, because I didn't exercise much. The biggest unanswered question is how different amounts of sleep and different bedtimes affect diet, energy, and exercise.

## Conclusion
The biggest finding was a moderate negative correlation between bedtime and energy. I expected deeper connections between sleep, bedtime, exercise, energy, and diet, but data quality was a hurdle: there wasn't enough variation to detect most patterns. Anecdotally, I think stress affected all the variables, sleep included, but I couldn't find a reliable way to track it. I tried to track it through doomscrolling, but couldn't record the times accurately, so that variable was dropped. My visualization approach, however, was mostly successful. The large overview plot and simpler supporting plots together provide the depth and breadth needed in an effective analysis, directing the eye from the big picture to the supporting details.

## References

### Claude chats
- [Spearman plot, tidying up](https://claude.ai/share/0439dfe8-eef5-48df-893a-9a505362a134)
- [Box plots, Q-Q plot, summary statistics, misc.](https://claude.ai/share/58d62dd1-22cb-4c6a-bfd7-af2d1eb09b56)
- [Time series (not included), overview plots](https://claude.ai/share/f5a07901-6b80-4666-84f4-484eb2c8253f)
