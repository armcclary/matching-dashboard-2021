# Matching Dashboard (2021)

**Where it started.** This is one of the first reporting dashboards I built, back in early 2021 when I was on a data operations team. I'm sharing it because it shows where my data work began, and because a lot of what I still care about today is already in it.

> **About the data:** The original data stayed with the team. This version uses sample data: the analysts are shown as Analyst A through G, and the numbers were created to reflect the kinds of patterns a team like this sees, so the analysis has something real to find.

![Dashboard preview](dashboard_preview.png)

## The problem

I was coaching a team of new hires who matched and validated incoming records every day. There was no easy way to see who was matching how much, how long they were spending on it, or who needed more support as they learned the work. The numbers lived in a production report that came out of the reporting system as a flat export.

## What I built in 2021

An Excel workbook that turned that export into a dashboard leads could filter themselves:

- **A data table** fed by the export, with helper columns for weekday, week, month, and workday vs. weekend.
- **Pivot tables and pivot charts** showing each analyst's matches and match minutes by day, with trendlines.
- **Slicers** for analyst, weekday, and month.
- **Built-in checks:** days under the 150-match average highlighted in red, weekend rows flagged, and duplicate rows highlighted for review.
- **A Read Me tab** with refresh steps, so the dashboard didn't depend on me.

### Built with the tools I had

I built this with what I had access to at the time: Excel and the report export. The data lived in a SQL database, but I didn't have a BI platform or a direct database connection for this work. So I designed around those limits and made Excel do as much of the work as it could: structured tables, helper formulas, pivot tables, slicers, and conditional formatting.

The process: export the report from the SQL-backed reporting system, paste it into the table, and click Refresh All. It took a couple of minutes each cycle, and anyone on the team could do it.

## What's in this repo

This is a rebuild of that workbook with sample data. It keeps the same idea and the same checks, plus the analysis layer I'd add today.

| Tab | What it does |
|---|---|
| **Dashboard** | Headline numbers, plus four charts: average matches per day by analyst, matches per hour by analyst, team matches by week, and average matches by weekday |
| **Analysis** | Key findings, a performance table for each analyst, weekday patterns, and weekly team volume. Everything is formula-driven. |
| **Data** | The record-level table with helper columns, weekend shading, under-target highlighting, and a duplicate check |
| **Read Me** | How to refresh it and what each input does |

The daily target (150) and the trend midpoint date are inputs on the Analysis tab. Change them and everything recalculates.

## The analysis

These findings come from the sample data in this repo:

1. **The team averages 167 matches per analyst-day**, above the 150 target, at 20.9 matches per hour.
2. **Analyst B is a ramp-up story, not a performance problem.** B averaged 137 a day overall and was under target on 54% of days. But B went from 101 a day before Feb 5 to 172 a day after, a 71% jump.
3. **Volume and efficiency rank people differently.** Analyst E has the highest daily volume (201) but also logs the most minutes. Analyst G is the most efficient, at 28.0 matches per hour vs. E's 22.3.
4. **Mondays are the slowest day** at 143 per analyst-day, 15% below average. Midweek is strongest, with Wednesday at 182. Before treating that as a performance issue, I'd check what's different about Mondays:
   - **The work:** Do weekend records pile up and come in messier, with more exceptions that take longer to match? If so, the Monday dip is the queue, not the people.
   - **The time:** Do Monday team meetings and email catch-up cut into matching hours? Compare matches per hour on Mondays to other days. If the rate holds steady and only the hours drop, it's a scheduling issue.
   - **What to try:** Move standing meetings off Monday mornings, sort or pre-stage the weekend backlog so the easy matches go first, and set a Monday-adjusted expectation instead of holding Monday to the same 150.
5. **Queue size drives output.** During the queue surge in the weeks of Feb 8 and Feb 15, team output rose to 6,633 to 6,825 matches a week, vs. a typical 5,308. Daily counts need that context before anyone gets judged on them.
6. **Analyst F is the one to talk to.** F was under target on 75% of days, barely changed over the period (130 to 140 a day), and works at a below-average rate (17.2 per hour). The first steps are checking F's workload mix and training.

**Recommendation:** Coach on matches per hour and on trend, not on raw daily counts alone. Give new hires a ramp-up target instead of the full 150.

## What I learned

- **Work with what you have.** The constraint was the tools, not the problem. A clear question and a well-built workbook got leads what they needed without new software or access.
- **You don't need full automation to deliver real value.** A manual refresh that takes two minutes, is documented, and can be repeated beat waiting months for a pipeline. Pick the level of automation that fits how often the data changes and how much is riding on it.
- **Documentation is part of the product.** The Read Me tab is why the original outlived my time on the team.
- **Build data quality checks in from the start.** Duplicate flags and weekend handling came from real problems in the data, not from a spec.
- **A dashboard shows what happened. The analysis says what to do about it.** The 2021 version showed who was above or below the line. The findings above are what a lead actually needs.

## What I'd do differently today

### Then vs. now

The pipeline has the same shape either way. What changes is the manual copy-and-paste step and what the data model knows about each analyst.

```mermaid
flowchart TB
  subgraph then["2021: manual refresh"]
    direction LR
    A1[SQL database] --> A2[Report export<br/>flat file] --> A3[Excel table<br/>copy and paste] --> A4[Pivot dashboard<br/>Refresh All]
  end
  subgraph now["Today: automated"]
    direction LR
    B1[SQL database] --> B2[SQL view<br/>runs nightly] --> B3[Data model<br/>adds tenure] --> B4[BI dashboard<br/>Power BI or Tableau]
  end
  then ~~~ now
```


- **Account for tenure.** Everyone on the team was a new hire, so many of the gaps between people were really about how long each person had been there. I'd add a start date for each analyst and compare them to others at the same point in their first weeks, not to the whole team.
- **Query the source directly** with Power Query, or a scheduled SQL view, instead of copy and paste.
- **Model the data properly.** Team-level totals belong in their own table, not repeated on every analyst row where they can be double-counted.
- **Use inputs, not hardcoded values.** The original had a fixed 150 threshold and fixed ranges. This rebuild moves the target and the midpoint date into input cells.
- **Measure against the work available.** Rates (matches per hour, share of the queue matched) are fairer than raw counts when the queue swings.
- **Version control and tests.** I'd keep the logic in SQL or Power Query under version control, with checks on row counts and totals.
- **Pick the tool for the audience.** Excel was right for a team this size. With more users, or a need for row-level security, I'd move it to Power BI, Tableau, or another analytic tool.

## More of my work

- [Lending Library Tracker](https://github.com/armcclary/lending-library-tracker): the checkout system and analysis for a nonprofit's baby carrier lending library.
- [Meetup Operations Tracker](https://github.com/armcclary/meetup-operations-tracker): how that nonprofit's meetups and biggest yearly event ran, from sign-in and staffing to fundraising.
- [Marketing Dashboard](https://github.com/armcclary/marketing-dashboard-2021): connecting web, email, and booking data with fuzzy matching, recreated with sample data.

## Files

- `Matching_Dashboard_2021.xlsx`: the workbook. It's all formulas and standard charts, so it opens in desktop Excel, Excel for the web, or Google Sheets without needing a refresh.
- `dashboard_preview.png`: a screenshot of the Dashboard tab.

## About

Built by **Amanda McClary** ([LinkedIn](https://www.linkedin.com/in/amanda-mcclary/) · [GitHub](https://github.com/armcclary) · [Tableau Public](https://public.tableau.com/app/profile/amanda.mcclary/vizzes)).
