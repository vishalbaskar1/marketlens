<h1 align="center">MarketLens</h1>

<p align="center">
  Product Intelligence | Predictive Analytics | Financial Forecasting
</p>

<p align="center">
  A data-driven platform designed to help Amazon sellers evaluate
  product opportunities and make informed inventory and investment decisions.
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#key-features">Features</a> ·
  <a href="#how-it-works">How It Works</a> ·
  <a href="#technology-stack">Technology</a> ·
  <a href="#getting-started">Getting Started</a>
</p>

**Live Demo:** [Explore MarketLens](https://marketlens-vishal.vercel.app)

**Demo Video:** watch a full walkthrough of the app on YouTube.

<a href="https://youtu.be/Pd5Fhnlqp78"><img src="https://img.youtube.com/vi/Pd5Fhnlqp78/maxresdefault.jpg" width="720" alt="MarketLens demo video"></a>

![MarketLens landing page](docs/screenshots/landing.png)

## Overview

MarketLens is a product intelligence and financial forecasting platform
designed to help Amazon sellers evaluate product opportunities before
investing in inventory.

The application combines predictive analytics, machine learning, and
interactive data visualization to assess product potential, estimate
future demand, and forecast financial performance.

MarketLens aims to simplify product research and support more informed
business decisions by bringing market analysis and financial projections
into a single platform.

## Business Objectives

- Identify promising product opportunities.
- Evaluate potential customer demand.
- Support inventory investment decisions.
- Estimate revenue, costs, and profitability.
- Assess the financial feasibility of new product launches.
- Reduce uncertainty in product selection and business planning.

## Key Features

### Product Opportunity Scoring

Evaluate potential products using an opportunity score from 0 to 100.
Products are assessed using characteristics such as pricing, reviews,
product category, and other market indicators.

The application also provides explanations of the factors that positively
or negatively influence each product's score.

<p align="center">
  <img src="docs/screenshots/opportunity-score.png"
       width="85%"
       alt="Product opportunity scoring dashboard">
</p>

### Financial Forecasting

Estimate the potential financial performance of a product before
committing to a launch.

Financial projections include:

- Estimated sales and demand
- Revenue
- Profit
- Profit margins
- Return on investment (ROI)
- Break-even performance

Users can explore monthly and yearly projections, including 12-month
and 24-month forecasting periods.

<p align="center">
  <img src="docs/screenshots/forecasting.png"
       width="85%"
       alt="Financial forecasting dashboard">
</p>

### Product Discovery

Search and explore existing Amazon product listings to identify
potential market opportunities and evaluate product characteristics.

### Launch Feasibility Analysis

Assess the potential financial viability of launching a new product
using estimated demand, costs, revenue, and profitability.

### Interactive Dashboard

Visualize product scores, financial metrics, and forecast results
through interactive charts and an accessible user interface.

### User Authentication

Create an account and securely sign in to access product scoring
and financial forecasting features.

## How It Works

1. Users search for an existing product or enter a new product idea.
2. A machine learning model evaluates relevant product characteristics.
3. The application generates an opportunity score and explains the
   factors influencing the result.
4. Financial forecasting models estimate potential sales, revenue,
   costs, and profitability.
5. Results are presented through an interactive dashboard to support
   product selection and business planning.

## Data and Analytics

MarketLens utilizes the Amazon Products Dataset 2023, which contains
approximately 1.4 million product listings.

Product analysis incorporates factors such as:

- Product pricing
- Discounts
- Customer reviews
- Product categories
- Product titles
- Historical purchasing indicators

Machine learning models use these characteristics to evaluate
product opportunities and generate financial projections.

The application incorporates Random Forest and XGBoost model
development, along with gradient-boosting models for financial
forecasting.

## Technology Stack

| Component | Technologies |
| --- | --- |
| Frontend | React, JavaScript, Tailwind CSS, Vite |
| Backend | Python, FastAPI |
| Machine Learning | XGBoost, Random Forest, scikit-learn |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Recharts |
| Authentication | Firebase Authentication |
| API Hosting | Google Cloud Run |
| Frontend Deployment | Vercel |

## System Architecture

MarketLens consists of three main components:

- **Frontend:** A React-based web application for product research,
  financial analysis, and data visualization.

- **Product Scoring API:** A machine learning service that evaluates
  product opportunities and generates explanatory scores.

- **Financial Forecasting API:** A service that provides estimated
  sales, revenue, profitability, and other financial projections.

The frontend communicates with both backend services through REST APIs,
while Firebase provides user authentication.

## Getting Started

### Prerequisites

- Git
- Node.js
- npm

### Installation

Clone the repository:

```bash
git clone https://github.com/vishalbaskar1/marketlens.git
cd marketlens/frontend
```

Install the required dependencies:

```bash
npm install
```

Configure the environment variables:

```bash
cp .env.example .env.local
```

Add the required Firebase configuration and backend service settings
to the environment file.

Start the application:

```bash
npm run dev
```

Open the local URL displayed in the terminal, typically:

```text
http://localhost:5173
```

The landing page and sample product demonstration can be accessed
without authentication. Full product scoring and forecasting
functionality requires authentication and access to the backend services.

## Project Structure

```text
marketlens/
├── docs/
│   └── screenshots/
├── frontend/
├── product_success/
├── sales_forecast/
├── Dockerfile
├── docker-compose.yml
└── README.md
```

| Directory | Description |
| --- | --- |
| `frontend/` | Web application and interactive dashboards |
| `product_success/` | Product opportunity scoring and machine learning |
| `sales_forecast/` | Sales and financial forecasting |
| `docs/` | Project documentation and screenshots |

## Data Limitations

Financial forecasts are based on simulated sales, cost, and historical
data derived from the Amazon product dataset.

Predictions should be interpreted as estimates rather than guaranteed
business outcomes. Real-world forecasting accuracy has not been
established.

MarketLens is intended to support business research, product evaluation,
and decision-making rather than replace real-world market validation.

## Future Improvements

- Integration with live market data.
- Inventory planning and replenishment recommendations.
- Supplier cost analysis.
- Seasonal demand forecasting.
- Competitor pricing analysis.
- Scenario-based financial planning.
- Enhanced forecasting accuracy using real sales data.