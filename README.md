# EcoRoute: Supply Chain Sustainability Optimization

A Product Management portfolio project demonstrating data-driven supply chain optimization with a focus on environmental sustainability and profitability.

## 🌍 Project Overview

This project analyzes 9,215 real shipping transactions to identify carbon reduction opportunities while maintaining profitability. Using the Eco-Efficiency formula (Profit/CO₂), the analysis shows how companies can achieve sustainability goals through data-driven logistics optimization.

## 🚀 Quick Start

1. **Run the analysis:**
```bash
python analyze_real_data.py
```

2. **View the dashboard:**
Open `docs/index.html` in your browser

3. **Review results:**
- `analyzed_logistics_data.csv` - Full dataset with analysis (9,215 shipments)
- `optimization_summary.txt` - Key metrics summary
- `docs/dashboard_data.json` - Visualization data

## 📊 Key Findings

### Optimization Results
- **CO₂ Reduction:** 422 kg (15% of target routes)
- **Profit Increase:** $4,500 (+10% on optimized routes)
- **Margin Impact:** +0.01% across entire operation
- **Target:** Top 10% high-carbon routes (96 shipments)

### Strategic Recommendations
1. **Modal Shift:** Transition high-carbon routes to more efficient transportation modes
2. **Carrier Optimization:** Focus partnerships on high-efficiency carriers
3. **Route Planning:** Prioritize routes that balance profit and environmental impact

## 💡 Methodology

### Eco-Efficiency Score
```
Score = Profit / CO₂ Emissions (kg)
```
Higher scores indicate better environmental and financial performance.

### High-Carbon Leakage Identification
Routes where:
- CO₂ emissions > median (1.72 kg)
- Profit < median ($1,016.70)

### Optimization Approach
- **Target:** Top 10% highest CO₂ routes
- **Solution:** Modal shift to more efficient transportation
- **Expected Impact:**
  - 15% CO₂ reduction on target routes
  - 10% cost savings from improved efficiency
  - 5% delivery time increase (acceptable trade-off)

## 📈 Dashboard Features

### Interactive Visualizations
- **Profit vs. Carbon Scatter Plot** - 10,000 shipments by transportation mode
- **Key Metrics Cards** - CO₂ reduction potential and margin impact
- **Carrier Analysis** - Performance rankings with phase-out recommendations
- **Technical Proof** - Python code snippets for calculations

### Dashboard Sections
1. **Overview** - Dataset statistics and key metrics
2. **CO₂ Reduction Potential** - 422 kg reduction opportunity
3. **Profit vs. Carbon Analysis** - Interactive scatter plot visualization
4. **Strategic Recommendations** - Modal shift and carrier optimization strategies
5. **Implementation Plan** - Actionable steps for deployment

## 🛠️ Technical Stack

- **Python 3.13** - Data analysis and processing
- **Pandas & NumPy** - Data manipulation
- **Plotly.js** - Interactive visualizations
- **Tailwind CSS** - Responsive UI design
- **HTML5** - Dashboard frontend

## 📁 Project Structure

```
supply-chain-sustainability/
├── analyze_real_data.py              # Main analysis script
├── docs/
│   ├── index.html                    # Interactive dashboard
│   └── dashboard_data.json           # Visualization data
├── data/
│   └── Supply_chain_logisitcs_problem.xlsx  # Real dataset
├── analyzed_logistics_data.csv       # Processed data with analysis
├── optimization_summary.txt          # Key metrics
└── README.md                         # This file
```

## 🎯 Skills Demonstrated

### Sustainability Analysis
- Carbon footprint calculation
- Eco-efficiency scoring
- Environmental impact assessment
- Sustainability goal alignment

### Product Management
- Data-driven decision making
- ROI analysis & business case development
- Strategic recommendations
- Stakeholder communication
- Impact quantification

### Technical Skills
- Python (Pandas, NumPy)
- Large dataset processing (10K+ records)
- Data visualization (Plotly.js)
- Statistical analysis
- CSV data management

### Business Strategy
- Opportunity identification
- Competitive analysis
- Trade-off evaluation
- Risk assessment
- Implementation planning

## 💼 Business Impact

### For Global Brands (Coca-Cola, PepsiCo)
- **Scope 3 Emissions:** Reduce by transitioning 1.16M kg CO₂ to efficient carriers
- **2030 Sustainability Pledge:** Meet targets through eco-efficient logistics partners
- **Industry Leadership:** Demonstrate commitment to Paris Agreement goals
- **Brand Value:** Appeal to environmentally conscious consumers (Gen Z/Millennials)

### Financial Benefits
- **Profit increase:** $4,500 from efficiency improvements
- **Margin improvement:** +0.01% across operations
- **Cost reduction:** 10% savings on optimized routes
- **Balanced approach:** Minor delivery time increase for significant CO₂ reduction

## 📧 Contact

**Donil Jaison**  
Email: donil.j23@iiits.in  
LinkedIn: [linkedin.com/in/donil-jaison-93a17428a](https://www.linkedin.com/in/donil-jaison-93a17428a/)  
Institution: IIIT Sri City

---

**Note:** This is a portfolio project showcasing product management, sustainability analysis, and data-driven decision-making capabilities using real supply chain logistics data.
