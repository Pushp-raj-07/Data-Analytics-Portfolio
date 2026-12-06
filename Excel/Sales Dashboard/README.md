# Excel Sales Dashboard

An interactive sales performance dashboard built in Excel using PivotTables and slicers on data covering 141 sales executives across 8 regions.

![Dashboard Preview](dashboard.png)

## The Problem

A sales team of 141 executives each has a 5-day target of 500 units. A manager needs quick answers: who is hitting the mark, who is falling behind, and how far is everyone from the goal?

## About the Data

- 141 sales executives across 8 regions: Chennai, Delhi, Mumbai, Nagpur, Patna, Pune, Ranchi, and Surat
- Daily unit sales across 5 days (`Day 1` to `Day 5`)
- Fixed target of **500 units** per executive
- Calculated fields: `Total Sales`, `Target Hit %`, and `Away From Target %`

## What the Dashboard Shows

| View | Question It Answers | Visual / Metric |
|---|---|---|
| 1 | Who are the top 5 sellers in a region? | Bar chart |
| 2 | Who are the bottom 5 sellers in a region? | Pie chart |
| 3 | How close are the top 5 to the target? | Target Hit % |
| 4 | How far are the bottom 5 from the target? | Line chart |

Clicking any region slicer at the top updates all four views together.

## Key Insights

- **Nobody reached the 500-unit target.** The highest performer was **Jagdish Chandra (Surat)** at **389 units** (77.8% of target).
- The lowest was **Omprakash O (Mumbai)** at **143 units** (28.6%), a gap of 246 units between top and bottom.
- Every region has a strong top performer (from 351 in Mumbai up to 389 in Surat), while low performers appear across all regions, pointing to individual coaching needs rather than a single weak city.

## Top and Bottom Performer by Region

| Region | Top Performer | Bottom Performer |
|---|---|---|
| Chennai | Miny Mole (384) | John D'Costa (211) |
| Delhi | Anikuttan (382) | Praveen Kumar (166) |
| Mumbai | Kahkasha Parveen / Mukesh Nagar (351) | Omprakash O (143) |
| Nagpur | Arvind Sharma (379) | Renu Pratap (206) |
| Patna | Janardan Mishra (355) | Raji Abraham (189) |
| Pune | Shubhanjali Joshi (367) | Dinesh Kumar (166) |
| Ranchi | Syed Saqib (369) | Pankaj Shelkey (156) |
| Surat | Jagdish Chandra (389) | Sheena Joseph / Arun Kumar (183) |

## How I Built It

The entire dashboard runs on PivotTables and PivotCharts connected to region slicers, without complex dashboard formulas. Each view uses a Top 5 or Bottom 5 filter on `Total Sales`.

## What I Learned

This project showed me how quickly PivotTables can turn 141 rows of raw daily numbers into an executive view a manager can read in seconds.

## Project File

- [Chapter - 10 - DASHBOARD PROJECT.xlsm](./Chapter%20-%2010%20-%20DASHBOARD%20PROJECT.xlsm): Raw data sheet and interactive dashboard sheet

---

Back to [Excel Projects](../README.md) | [Main Portfolio](../../README.md).
