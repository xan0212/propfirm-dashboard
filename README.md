# Prop Firm Performance Dashboard

A React dashboard for analysing a systematic trading strategy against the rules of proprietary ("prop") trading firms. It answers the questions a funded trader actually has: *How likely am I to pass this firm's evaluation? How should I size positions? What can I realistically earn?*

**Live demo:** [propfirm-dbt.netlify.app](https://propfirm-dbt.netlify.app)

## Features

| Tab | What it does |
| --- | --- |
| **Monte Carlo** | Simulates thousands of possible equity paths using a block bootstrap of historical trades (keeping streaks intact) and reports how many pass, bust or stay incomplete |
| **Sizing Engine** | Compares Kelly, half-Kelly and fixed-fractional position sizing, including broker lot caps |
| **Pass Rate** | Estimates the probability of passing each firm's evaluation under its specific rules |
| **Rules Audit** | Checks the trade history against each firm's drawdown, daily loss, consistency and minimum-day rules |
| **Winners Analysis** | Breaks down where profits come from: winning streaks, outliers and trade distribution |
| **Period Analysis** | Monthly and yearly performance, drawdowns and recovery |
| **Alpha / Beta** | Performance relative to the underlying market |
| **Projections and Income Calc** | Forward projections and expected payouts after profit splits and fees |
| **Trade Log and Export** | Browse every trade and export results |

Firm presets include FTMO, Alpha Futures and QT, each with its own profit target, drawdown type (static, trailing or end-of-day), daily loss limit, consistency rule and profit split.

## Tech stack

- **React 18** with **Vite**
- **Recharts** for charts
- **PapaParse** for loading trade data from CSV
- **lucide-react** for icons
- Deployed on **Netlify**

## Run locally

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production build in dist/
```

## What I learned

- Turning statistical ideas (bootstrap resampling, Kelly criterion, drawdown modelling) into something a non-specialist can read at a glance
- Encoding real-world business rules precisely: each firm's rules differ in small ways that change the outcome
- Building a large single-page React app with many interactive views and keeping it fast

## Author

Darren Raboy · [LinkedIn](https://www.linkedin.com/in/darren-raboy-666519349/) · [GitHub](https://github.com/xan0212)
